# Pipecat Voice Agent with Gatekeeper

A Python Pipecat app whose external API usage is controlled by a separate Go rate and concurrency limiter.

> Items marked **(verify)** are inferred from file names or typical Pipecat design. Check them against the code.

## Architecture

```mermaid
flowchart LR
    U[User] <--> A["Pipecat app :3000"]
    A --> P["STT / LLM / TTS providers (verify)"]
    A --> S["search.py (verify)"]
    A -- "gk.py over HTTP" --> G["Go gatekeeper :8081"]
    G --> M[(Memory store)]
    G -. "if REDIS_URL is set" .-> R[(Redis)]
```

## Voice pipeline (verify)

```mermaid
flowchart LR
    IN[Transport input] --> STT --> UC[User context] --> LLM --> TTS --> OUT[Transport output] --> AC[Assistant context]
```

Data moves through the pipeline as **frames**. Each stage is a processor that consumes some frames and passes others on.

## Components

| File | Role |
|---|---|
| `pipecat_agent.py` | Builds and runs the agent **(verify)** |
| `limits_processor.py` | Applies limits inside the pipeline **(verify)** |
| `search.py` | Search tool **(verify)** |
| `gk.py` | Gatekeeper client |
| `requirements.txt` | Python dependencies |
| `gatekeeper/main.go` | Limiter server (separate folder) |
| `gatekeeper/redis.go` | Redis store |

## Request flow

```mermaid
sequenceDiagram
    participant App
    participant GK as Gatekeeper
    participant API as Provider
    App->>GK: /acquire
    alt allowed
        GK-->>App: allowed, lease_id if requested
        App->>API: call
        App->>GK: /renew (long leases, every 20s)
        App->>GK: /adjust (cost correction)
        App->>GK: /release (leases)
    else rejected
        GK-->>App: not allowed, retry_after_ms
        App->>App: wait and retry within max_wait
    end
```

## Patterns

- **Sidecar-style limiter:** limits live in their own process.
- **Token budgets:** each resource has capacity that refills.
- **Leases with TTL:** a crashed client's slot expires on its own.
- **Heartbeat:** `keep_alive` renews long leases.
- **Bounded retry:** `acquire` waits at most `max_wait` (1.5s by default).
- **Fail open:** if the gatekeeper call fails, the request is allowed.

## Setup

Start the gatekeeper:

```bash
cd ~/Downloads/gatekeeper-rate-limiter/gatekeeper
export GATEKEEPER_TOKEN=$(openssl rand -hex 32)
go run .
```

Add to the app's `.env`:

```
GATEKEEPER_URL=http://127.0.0.1:8081
GATEKEEPER_TOKEN=<same token as the server>
```

Then, in a second terminal, install dependencies and start the app:

```bash
pip install -r requirements.txt
python pipecat_agent.py   # (verify) start command
```

API docs: http://localhost:3000/docs

## Troubleshooting

| Symptom | Fix |
|---|---|
| `address already in use` | `lsof -nP -iTCP:8081 -sTCP:LISTEN`, then stop that process |
| `gatekeeper unavailable` with 401 | Make both tokens match |
| `gatekeeper unavailable` with connection error | Start the server and check the URL |

## Limitations

- A wrong token also fails open, so limits are silently off.
- The memory store resets when the server restarts.
- A `ttl_ms` under 20000 expires before the first renewal.
