# CoWatch Server (StreamRoom)

**A real-time watch-party backend in Go.** Users create a room, upload a video straight to cloud object storage, and everyone in the room stays on the same frame. The server owns a single playback clock for each room and pushes it to every client over WebSockets.

![Go](https://img.shields.io/badge/Go-1.26-00ADD8?logo=go&logoColor=white)
![Echo](https://img.shields.io/badge/Echo-v4-informational)
![WebSockets](https://img.shields.io/badge/WebSockets-gorilla-black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-GORM-336791?logo=postgresql&logoColor=white)
![Cloudflare R2](https://img.shields.io/badge/Cloudflare-R2%20%2F%20S3-F38020?logo=cloudflare&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-HLS%20%2B%20NVENC-007808?logo=ffmpeg&logoColor=white)

---

## Highlights

- **The server keeps the playback clock.** Each room stores only `(isPlaying, anchorPositionMs, lastUpdated)` and works out the live position as `anchor + (now − lastUpdated)`. Clients never send their own clock, so drift between clients cannot build up, and a client that joins late can be told exactly where playback is.
- **Concurrent room engine.** Each WebSocket client runs its own read loop goroutine. Room state is protected by a `sync.Mutex` for each room, and the room registry by a `sync.RWMutex`. A ticker loop for each room sends the state frame every 500 ms and removes dead connections and empty rooms. The loop stops through a `context.Context` cancel function.
- **Uploads skip the server.** The server signs an **S3 presigned PUT URL** for Cloudflare R2 using the AWS SDK v2. The URL is scoped to one object key and expires after 15 minutes. The client sends the video bytes straight to R2, so large uploads use no API server bandwidth or memory.
- **Adaptive streaming with GPU encoding.** An FFmpeg pipeline transcodes each upload in a single pass into **720p and 480p HLS renditions** made of 2-second segments, and writes a master `.m3u8` playlist that players such as ExoPlayer or hls.js can use for adaptive bitrate. It encodes on **NVIDIA NVENC (`h264_nvenc`)** when a GPU is available and falls back to `libx264` otherwise. The keyframe interval is fixed (`-g 60`) so segment boundaries line up cleanly.
- **Layered design.** The code is split into `handler → service → domain`, with separate packages for view DTOs, storage adapters and the database. Errors are typed (`BadRequest`, `NotFound`, `Conflict`, …) and one central Echo error handler turns them into consistent JSON responses.
- **Ready for production.** The server shuts down gracefully on SIGINT/SIGTERM/SIGQUIT and gives in-flight requests 5 seconds to finish. Configuration comes from environment variables (12-factor). A JWT-protected `/api/v1` route group is in place. The PostgreSQL connection through GORM is a singleton, and a health probe reports connection-pool statistics.

---

## Architecture

```
            ┌──────────────┐   1. POST /api/room/create        ┌─────────────────────┐
            │              │ ────────────────────────────────▶ │                     │
            │    Client    │ ◀── room_id + presigned PUT URL ─ │   Go API (Echo)     │
            │ (web/mobile) │                                   │                     │
            │              │   3. WS /api/room/join?room_id=   │  ┌───────────────┐  │
            │              │ ◀═══════════════════════════════▶ │  │ Room Engine   │  │
            └──────┬───────┘   PLAY / PAUSE / SEEK  ⇄  sync    │  │ (goroutines,  │  │
                   │                                           │  │  mutex, tick) │  │
                   │ 2. PUT video (direct, presigned)          │  └───────────────┘  │
                   ▼                                           └──────────┬──────────┘
         ┌───────────────────┐                                            │
         │  Cloudflare R2    │ ◀── HLS renditions (720p/480p) ──  FFmpeg / NVENC
         │  (S3-compatible)  │                                   transcoding pipeline
         └───────────────────┘                                            │
                                                                  PostgreSQL (GORM)
```

### How sync works

| Event   | State change on the server                                              |
|---------|-------------------------------------------------------------------------|
| `PLAY`  | `isPlaying = true`, `lastUpdated = now`. The clock resumes from the anchor |
| `PAUSE` | `anchor = livePosition()`, `isPlaying = false`. The exact frame is frozen |
| `SEEK`  | `anchor = position_ms`, `lastUpdated = now`. A new anchor is forced      |
| *tick*  | Every 500 ms, send `{ "is_playing": bool, "ms": livePosition() }` to all clients |

Because the server sends the *authoritative position* and not individual events, a client that missed a message or joined late corrects itself on the next tick.

---

## Project structure

```
cmd/server/          entry point and graceful shutdown
internal/
  server/            Echo bootstrap, middleware, route registration, error handler
  handler/           HTTP and WebSocket handlers (rooms, video)
  service/           business logic: room lifecycle, uploads, FFmpeg/HLS transcoding
  domain/            Room model, playback clock, broadcast loop, room registry
  views/             request/response DTOs
storage/             Cloudflare R2 / S3 client and presigned URL generation
db/                  PostgreSQL connection (GORM) and health stats
errz/                typed domain errors mapped to HTTP status codes
util/                enums (PLAY/PAUSE/SEEK…) and helpers
```

---

## API

| Method | Endpoint                         | Description                                          |
|--------|----------------------------------|------------------------------------------------------|
| POST   | `/api/room/create`               | Create a room. Returns `room_id` and a presigned upload URL |
| GET    | `/api/room/find?room_id=`        | Look up a room                                       |
| GET    | `/api/room/join?room_id=`        | **Switch to a WebSocket** and join the room's sync stream |
| GET    | `/api/video/upload?room_id=`     | Get a new presigned R2 upload URL                    |
| GET    | `/public/health`                 | Liveness probe                                       |

**Client → server (WebSocket)**
```json
{ "action": "SEEK", "position_ms": 93500 }
```

**Server → client (every 500 ms)**
```json
{ "is_playing": true, "ms": 94012 }
```

---

## Getting started

### Prerequisites
- Go 1.26+
- PostgreSQL
- A Cloudflare R2 bucket, or any S3-compatible bucket
- FFmpeg (optional: an NVIDIA GPU for NVENC encoding)
---

## Roadmap
- Store rooms in Redis pub/sub so the server can run as several stateless instances behind a load balancer
- Trigger HLS transcoding from R2 upload events (queue worker) and serve the output through the Cloudflare CDN
- Host/guest roles, room passwords and chat
- Correct for each client's latency using RTT measured with ping/pong frames

---

## Resume bullet points

> **CoWatch: Real-Time Synchronized Video Streaming Platform** · *Go, WebSockets, PostgreSQL, Cloudflare R2 (S3), FFmpeg*
> - Built a Go backend where the server keeps one playback clock for each room and sends it over WebSockets every 500 ms, so all viewers stay in sync on PLAY, PAUSE and SEEK and late joiners catch up automatically.
> - Wrote a concurrent room engine with a goroutine for each client, mutex-protected shared state, context-based shutdown of each room, and automatic cleanup of dead connections and empty rooms.
> - Moved video uploads off the API server by issuing 15-minute S3 presigned URLs, so clients upload straight to Cloudflare R2.
> - Built an FFmpeg pipeline that transcodes uploads into adaptive-bitrate HLS (720p and 480p, 2-second segments) on NVIDIA NVENC, with a CPU (`libx264`) fallback.
> - Structured the service in layers (handler, service, domain) with typed errors and central handling, JWT middleware, GORM/PostgreSQL, and graceful shutdown.
