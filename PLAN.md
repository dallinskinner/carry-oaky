# Carry Oaky — Karaoke Queue App: Implementation Plan

## Overview

A web-based karaoke queue app. A host device (iPad or laptop) plays songs via
Apple Music with lyrics. Guests on any device join via URL or QR code, search
the Apple Music catalog, enter their name, and add songs to the shared queue.
The host manages the queue and controls playback from the same web interface.

---

## Tech Stack

| Layer | Choice | Reason |
|---|---|---|
| Framework | Next.js 14 (App Router) | Full-stack, works great on Vercel |
| Hosting | Vercel | Simple deploys, edge functions |
| Real-time | PartyKit | Purpose-built WebSocket rooms, integrates cleanly with Next.js/Vercel |
| Database | Upstash Redis | Serverless-friendly, perfect for ephemeral queue data |
| Apple Music | MusicKit JS | Official Apple web SDK — search + playback in the browser |
| QR codes | `qrcode.react` | Lightweight, no server needed |

---

## Key Technical Constraints & Decisions

### 1. WebSockets on Vercel
Vercel serverless functions don't support persistent connections. PartyKit runs
alongside the Vercel app as a separate lightweight WebSocket server. It handles
all real-time room state (queue changes, now-playing updates). The Next.js API
routes handle room creation and queue persistence to Redis.

### 2. Apple Music via MusicKit JS
- Requires an **Apple Developer account** and a MusicKit identifier + private key.
- The host logs in with their Apple Music account client-side via `music.authorize()`.
- MusicKit JS handles catalog search and playback entirely in the browser —
  no audio proxying needed.
- Lyrics: Apple Music's native lyrics are only available in native apps. For web,
  the plan is to use the host device's Apple Music app side-by-side, or
  optionally fetch and display TTML lyrics via the Apple Music API (post-MVP).

### 3. Guest access
- No login required for guests — just a name and the room URL.
- The name is saved to `localStorage` for convenience on return visits.
- Guests can search the Apple Music catalog without authenticating (search uses
  the host's developer token only, not a user token).

### 4. Host authentication
- When the host creates a room, a `hostToken` (UUID) is generated and stored
  both in Redis (alongside the room) and in the host's `localStorage`.
- All host-only actions (remove, reorder, skip) include this token in the
  request, validated server-side in PartyKit and API routes.

---

## Architecture Diagram

```
┌─────────────────────┐        ┌─────────────────────┐
│   Guest Device(s)   │        │    Host Device       │
│   (any browser)     │        │  (iPad / Laptop)     │
│                     │        │                      │
│  /[roomCode]        │        │  /host/[roomCode]    │
│   - Enter name      │        │   - MusicKit player  │
│   - Search songs    │        │   - Queue manager    │
│   - View queue      │        │   - QR code display  │
└────────┬────────────┘        └──────────┬───────────┘
         │ WebSocket                       │ WebSocket
         │                                 │
         ▼                                 ▼
┌─────────────────────────────────────────────────────┐
│                    PartyKit Server                  │
│          (one Room instance per roomCode)           │
│   - Broadcasts queue:update to all connected clients│
│   - Validates hostToken for privileged actions      │
└───────────────────────┬─────────────────────────────┘
                        │ Read/Write queue state
                        ▼
              ┌─────────────────┐
              │  Upstash Redis  │
              │  room:{code}    │
              │  queue:{code}   │
              └─────────────────┘
                        ▲
                        │ API routes (room creation, token gen)
              ┌─────────────────┐
              │  Next.js on     │
              │  Vercel         │
              └─────────────────┘
```

---

## Project Structure

```
carry-oaky/
├── app/
│   ├── page.tsx                         # Landing: create or join
│   ├── host/
│   │   └── [roomCode]/
│   │       └── page.tsx                 # Host view
│   ├── [roomCode]/
│   │   └── page.tsx                     # Guest view
│   └── api/
│       ├── rooms/
│       │   └── route.ts                 # POST: create room
│       ├── rooms/[code]/
│       │   └── route.ts                 # GET: room info
│       └── musickit-token/
│           └── route.ts                 # GET: MusicKit developer JWT
├── components/
│   ├── QueueList.tsx                    # Shared queue display
│   ├── SongSearch.tsx                   # Apple Music catalog search
│   ├── MusicKitPlayer.tsx               # Playback controls (host only)
│   ├── NowPlaying.tsx                   # Banner: current song + singer
│   ├── QRCodeDisplay.tsx                # QR code + room code
│   └── AddToQueueModal.tsx              # Name input + confirm add
├── lib/
│   ├── musickit.ts                      # Token generation (server-side)
│   ├── redis.ts                         # Upstash client + queue helpers
│   └── rooms.ts                         # Room creation, lookup, expiry
├── party/
│   └── index.ts                         # PartyKit server (WebSocket logic)
├── hooks/
│   ├── useQueue.ts                      # WebSocket queue subscription
│   └── useMusicKit.ts                   # MusicKit JS init + auth
├── types/
│   └── index.ts                         # Shared TypeScript types
└── .env.local.example
```

---

## Data Models

### Room (Redis hash `room:{code}`)
```typescript
interface Room {
  code: string           // 6-char alphanumeric, e.g. "ROCK42"
  hostToken: string      // UUID, used to authenticate host actions
  createdAt: number      // Unix timestamp
  expiresAt: number      // createdAt + 24 hours (also set as Redis TTL)
}
```

### Queue Item (Redis sorted set `queue:{code}`, scored by position)
```typescript
interface QueueItem {
  id: string             // UUID
  songId: string         // Apple Music catalog ID (e.g. "1440845662")
  title: string
  artist: string
  albumArtUrl: string
  durationMs: number
  singerName: string     // Person who queued the song
  addedAt: number        // Unix timestamp
  status: 'queued' | 'playing' | 'played'
}
```

---

## WebSocket Events (PartyKit)

### Client → Server
```typescript
{ type: 'queue:add',     item: Omit<QueueItem, 'id' | 'addedAt' | 'status'> }
{ type: 'queue:remove',  id: string,              hostToken: string }
{ type: 'queue:reorder', orderedIds: string[],    hostToken: string }
{ type: 'queue:next',    hostToken: string }       // advance to next song
```

### Server → All Clients (broadcast on any queue change)
```typescript
{ type: 'queue:update',  items: QueueItem[],  nowPlaying: QueueItem | null }
```

---

## Pages & UX

### `/` — Landing
- **"Host a session"** button → calls `POST /api/rooms` → redirects to `/host/[code]`
- **"Join a session"** input → enter room code → redirects to `/[code]`

### `/host/[roomCode]` — Host View
Protected by hostToken in localStorage. Redirects to `/` if missing.

Layout (two-column on desktop, stacked on iPad):
- **Left**: Now Playing banner (album art, title, artist, singer name) +
  MusicKit playback controls (play/pause, skip) + queue list with drag handles,
  singer names, and remove buttons
- **Right**: QR code + copyable join URL + room code in large text

### `/[roomCode]` — Guest View
- On first visit: prompt for name (saved to localStorage)
- Search box (queries Apple Music catalog via MusicKit JS developer token)
- Search results with album art, title, artist
- Tap a result → confirm modal showing singer name + "Add to queue" button
- Live queue list below search (read-only, updates via WebSocket)

---

## API Routes

### `POST /api/rooms`
Creates a new room. Generates a 6-char room code and a hostToken UUID, persists
to Redis with a 24-hour TTL. Returns `{ code, hostToken }`.

### `GET /api/rooms/[code]`
Returns room metadata (minus hostToken). Used to verify a room exists before
showing the guest join page.

### `GET /api/musickit-token`
Generates and returns a signed MusicKit developer JWT (valid 12 hours). The
token is signed server-side using the Apple private key from env vars so the key
is never exposed to the client.

---

## Environment Variables

```bash
# Apple MusicKit (from Apple Developer portal)
APPLE_TEAM_ID=            # 10-char team ID
APPLE_KEY_ID=             # MusicKit key ID
APPLE_PRIVATE_KEY=        # Contents of the .p8 file (with newlines as \n)

# Upstash Redis
UPSTASH_REDIS_REST_URL=
UPSTASH_REDIS_REST_TOKEN=

# PartyKit
NEXT_PUBLIC_PARTYKIT_HOST=  # e.g. carry-oaky.yourname.partykit.dev

# App URL (for QR codes)
NEXT_PUBLIC_APP_URL=        # e.g. https://carry-oaky.vercel.app
```

---

## Implementation Phases

### Phase 1 — Core infrastructure
- [ ] Initialize Next.js project with TypeScript + Tailwind
- [ ] Set up Upstash Redis client
- [ ] Set up PartyKit project
- [ ] Implement room creation API + landing page

### Phase 2 — Guest queue flow
- [ ] Guest join page with name prompt
- [ ] MusicKit JS initialization (fetch developer token, no user auth needed for search)
- [ ] Song search component querying Apple Music catalog
- [ ] Add-to-queue action via PartyKit WebSocket
- [ ] Live queue display updating via WebSocket

### Phase 3 — Host controls
- [ ] Host view layout with queue management
- [ ] MusicKit JS user authorization (host logs in with Apple Music)
- [ ] Playback controls (play/pause, skip to next via MusicKit JS)
- [ ] Remove song from queue
- [ ] Drag-to-reorder queue
- [ ] QR code + join URL display

### Phase 4 — Polish
- [ ] Room expiry and cleanup
- [ ] Mobile-responsive guest view
- [ ] Rate limiting (max N songs per singer in queue at once)
- [ ] "Already in queue" duplicate detection
- [ ] Loading/error states throughout
- [ ] Deployed to Vercel + PartyKit

---

## Open Questions / Post-MVP

- **Lyrics display**: Could fetch TTML lyrics via the Apple Music API
  (`GET /v1/catalog/{storefront}/songs/{id}/lyrics`) and render a scrolling
  karaoke view synced to playback time from MusicKit JS's `currentPlaybackTime`.
- **Song history**: Keep a log of played songs per session.
- **Crowd voting**: Guests upvote songs to bubble them up in the queue.
- **Singer rotation**: Enforce fair turn-taking so one person can't queue 10 songs in a row.
