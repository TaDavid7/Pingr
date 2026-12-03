# Pingr

A Discord bot that tells you about concerts near you and game deals under your price.
Subscribe with a slash command. Pingr polls Ticketmaster and CheapShark, notices what's
new or changed, and mentions you in Discord.

```
/subscribe concerts zip:94110 radius:25 genre:Rock
/watch game:Hades under:20
/list
/unsubscribe id:12
```

You hear about:

- **new** shows or deals matching a subscription. The first poll after you subscribe
  sends one summary of what's already out there, not one alert per item.
- **changes** to the ones you follow: a price drop, a new date or venue, a cancellation.
- shows **starting soon** (within a day) and tickets going **on sale soon** (within an hour).

Built with **Java 17**, **Spring Boot**, **PostgreSQL** and Flyway, and tested against
real Postgres with Testcontainers.

---

## What's in this repo

The app has two parts. They share one database and one delivery pipeline.

| Part | What it does | Where it sends |
| --- | --- | --- |
| **Discord bot** (the main product) | Slash commands create subscriptions. A poller checks Ticketmaster and CheapShark, finds what's new or changed, and alerts the subscriber. | One Discord channel through a webhook, mentioning each user |
| **Notification API** | `POST /api/notifications` queues any message. Other programs can use Pingr's delivery (retries, idempotency, status tracking) without the bot. | Discord or Slack, per request |

Slack is only reachable through the API. Bot alerts always go to Discord.

## What you need

- Docker Desktop (to run everything, and for the tests)
- Git
- Java 17, only to run outside Docker
- A Discord server you can manage

All configuration comes from environment variables. None of them stops the app from
starting; a missing one turns off only the feature that needs it.

| Variable | Needed for | Without it |
| --- | --- | --- |
| `DISCORD_WEBHOOK_URL` | Posting alerts, and API sends to Discord | Sends fail, retry, then end as `DEAD` |
| `DISCORD_APPLICATION_ID` | Registering the slash commands | Commands aren't registered at startup |
| `DISCORD_BOT_TOKEN` | Registering the slash commands | Same as above |
| `DISCORD_PUBLIC_KEY` | Verifying requests Discord sends to `/discord/interactions` | Every interaction is rejected, so commands don't work |
| `DISCORD_GUILD_ID` | Optional. Registers commands to one server, where they appear at once | Commands are global and take up to an hour to appear |
| `TICKETMASTER_API_KEY` | Optional. Concert alerts | `/subscribe concerts` replies that it's unavailable; `/watch` still works (CheapShark needs no key) |
| `SLACK_WEBHOOK_URL` | Optional. API sends with `"channel": "SLACK"` | Those sends fail |

---

## Setup

### 1. Clone

```bash
git clone https://github.com/TaDavid7/Pingr.git
cd Pingr/pingr
```

### 2. Create the Discord application

1. At https://discord.com/developers/applications, create an application.
2. On **General Information**, copy the **Application ID** and the **Public Key**.
3. On **Bot**, reset and copy the **Token**.
4. Invite it to your server: **OAuth2 → URL Generator**, tick `applications.commands`,
   and open the generated URL.

### 3. Create the channel webhook

In your server, open the alert channel's settings → **Integrations → Webhooks → New
Webhook**, and copy the URL. Name the webhook "Pingr". Members see that name as the
sender of every alert.

Optional, for Slack: create a Slack app, turn on **Incoming Webhooks**, add one to a
channel, and copy its URL.

### 4. Write `.env`

Create `pingr/.env`, next to `docker-compose.yml`. It is gitignored.

```ini
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/...
DISCORD_APPLICATION_ID=...
DISCORD_PUBLIC_KEY=...
DISCORD_BOT_TOKEN=...
# Optional: your server's ID (turn on Developer Mode, right-click the server, Copy Server ID)
DISCORD_GUILD_ID=...

# Optional: a Consumer Key from developer.ticketmaster.com
TICKETMASTER_API_KEY=...
# Optional
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/...
```

### 5. Run

```bash
docker compose up --build
```

This starts PostgreSQL and the app. Compose waits for the database to pass its health
check, and Flyway applies the migrations on startup. The slash commands are registered
on every start.

### 6. Make it reachable from Discord

Discord sends slash commands to your app over public HTTPS, so locally you need a
tunnel:

```bash
cloudflared tunnel --url http://localhost:8080     # or: ngrok http 8080
```

In the developer portal, under **General Information**, set **Interactions Endpoint
URL** to `https://<your tunnel host>/discord/interactions` and save. Discord tests the
URL when you save it, so the app must be running.

### 7. Try it

In your server, run `/watch game:Hades under:20`. You'll get a summary of the current
deals, then a mention when a new deal turns up or a price changes. The poller runs
every minute, and checks each distinct subscription once an hour.

### Useful URLs

- Swagger UI: http://localhost:8080/swagger-ui.html
- Health: http://localhost:8080/actuator/health
- Postgres from the host: `localhost:5442` (user `postgres`, password `pass`)

To stop, press `Ctrl+C`, then run `docker compose down`. Add `-v` to also delete the
database volume.

### Running outside Docker

Start only the database, then run the app from Gradle:

```bash
docker compose up -d postgres
./gradlew bootRun          # .\gradlew.bat bootRun on Windows
```

The defaults in `application.yml` already point at `localhost:5442`. In this mode the
app does **not** read `.env`, so set the variables in your shell.

---

## Using the notification API

```bash
curl -i -X POST http://localhost:8080/api/notifications \
  -H "Content-Type: application/json" \
  -d '{"title":"Test alert","body":"Hello from the API","channel":"DISCORD",
       "externalSource":"manual","externalId":"42"}'

curl http://localhost:8080/api/notifications/1
```

`title`, `body`, `externalSource` and `externalId` are required. `channel` is `DISCORD`
(default) or `SLACK`, and `priority` is `NORMAL` (default) or `HIGH`.

`POST` returns **202 Accepted**: the message is queued, not yet sent. Check
`GET /api/notifications/{id}` for the outcome:

| status | meaning |
| --- | --- |
| `QUEUED` | accepted, not yet attempted |
| `SENDING` | a dispatcher is sending it right now |
| `SENT` | the provider accepted it |
| `RETRY` | last attempt failed; `nextAttemptAt` says when the next one is due |
| `DEAD` | gave up after 5 attempts; `lastError` says why |

Posting the same `externalSource` + `externalId` + `channel` again returns **200** with
the existing row, not a duplicate.

---

## How it works

```
/subscribe ─► feeds ─► poller ─► source (Ticketmaster, CheapShark) ─► change detection ─► outbox ─► Discord
                         ▲                                                  │
                    poll_groups                                  events, feed_events
```

- **Feeds and groups.** Each subscription is a feed: a source and its query params.
  Feeds that ask the same thing form one poll group, so ten people watching the same
  area cost one API call.
- **Polling.** Every minute the poller claims the groups that are due
  (`FOR UPDATE SKIP LOCKED`, so several instances can run safely), fetches each one
  once, and reschedules it an hour later. A failing group backs off exponentially and
  respects the API's `Retry-After`. Requests stay within each API's rate limits
  (`polling.rateLimits` in `application.yml`).
- **Sources** only fetch and normalise. To add one, add a `SourceType` value and one
  `@Component` that implements `Source`.
- **Change detection** keeps the last state of every item, with a content hash over its
  dates, venue, price and status. A new item or a changed hash becomes an alert in the
  same transaction that records it, so an alert is never lost and never sent twice.
- **Reminders** come from a job that looks for events starting soon or going on sale
  soon.

### Delivery

Nothing is sent inline. Every alert, and every `POST /api/notifications`, writes a row
to an outbox. A background dispatcher picks it up within a few seconds, calls the
webhook outside any database transaction, and writes the result back. Failed sends
retry with exponential backoff (30s, doubling, capped at an hour, with jitter). Every
attempt is recorded in `delivery_logs`. A reaper requeues rows left in `SENDING` by an
instance that crashed. Timings are under `notifications.*` in `application.yml`.

### Project layout

All code is in `pingr/src/main/java/com/david/pingr/`:

| Package | Contents |
| --- | --- |
| `discord/` | Slash command definitions, registration, signature checks, the interactions endpoint |
| `feed/` | Subscriptions (feeds) and their limits |
| `polling/` | Poll groups, the scheduler, leases and backoff |
| `source/` | The `Source` interface, Ticketmaster and CheapShark, rate limiting |
| `alert/` | Change detection, alert text, the reminder job |
| `outbox/` | The dispatcher and reaper that drain the outbox |
| `notify/` | Discord and Slack webhook senders |
| `notification_request/` | The REST API and the outbox rows |

Migrations are in `pingr/src/main/resources/db/migration/`.

## Tests

```bash
./gradlew test
```

Integration tests run against a real PostgreSQL container (Testcontainers), so **Docker
must be running**. They use the same `postgres:15` image as Compose. Flyway applies the
migrations and Hibernate validates the schema against the entities, so a passing suite
means the migrations and the entities agree. The external APIs and Discord are stubs,
so no test needs a key or network access.

## CI and deployment

GitHub Actions runs the tests and a JaCoCo coverage gate on every push and pull request.

Pingr runs locally with Docker Compose. It reads all configuration from environment
variables and ships as a single Docker image, so it can run on any container host with a
PostgreSQL database. An earlier version ran on AWS App Runner with RDS PostgreSQL, with
images pushed from CI through GitHub OIDC. It was taken down to avoid hosting costs.

---

## Future improvements

- Google Calendar as a source, alongside Ticketmaster and CheapShark
- Alert when a deal that ended comes back
- Per-user webhooks (`users.webhook_url` exists; the dispatcher doesn't read it yet)
- A rate limit shared between instances (Redis), to run more than one
- JWT security for the REST API

---

## Author

Made by David T.

## License

Licensed under the Apache License 2.0. See the [LICENSE](LICENSE) file for details.
