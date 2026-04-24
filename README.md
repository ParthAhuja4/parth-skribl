# skribl

## 1. What This Project Does

`skribl` is a multiplayer drawing-and-guessing game. Players enter a room, one player chooses a word and draws it, everyone else sends guesses over the live socket connection, and the server scores the round and rotates to the next drawer. The app also includes invite links, custom words, vote-kick, reconnect handling, AFK cleanup, word submission, and a small set of health/admin/audio proxy HTTP routes.

Tech stack: React + Vite frontend, Express + Socket.IO backend, Redis-backed room storage with in-memory fallback, anonymous localStorage token identity, no relational database.

## 2. Architecture Overview

```text
+---------------------------+         Socket.IO + a few REST calls
| React/Vite client         | <------------------------------------+
|                           |                                      |
| - JoinGameForm.tsx        |                                      |
| - Lobby.tsx               |                                      |
| - Game.tsx                |                                      |
| - RoomContext.tsx         |                                      |
| - MessagesContext.tsx     |                                      |
+-------------+-------------+                                      |
              |                                                    |
              v                                                    |
+-------------+-------------+        Redis JSON keys / fallback    |
| Express + Socket.IO       | <----------------------------------> |
| server/src/server.ts      |                                      |
| server/src/socket/*       |                                      |
| server/src/game/*         |                                      |
+------+------+-------------+                                      |
       |                                                           |
       |                                        |
       |                                                           |
       +--> /api/words REST route                                  |
            server/src/routes/words.ts                             |
```

Communication protocol:

- The game itself is not REST-driven. The core flow uses Socket.IO events such as `joinRoom`, `startGame`, `wordSelect`, `draw`, `guess`, `leaveRoom`, `voteKick`, and `voteKickCast`.
- REST is used only for `GET /health*`, `POST /api/words`, `GET /api/words/stats`, and the audio proxy endpoints in `server/src/server.ts`.

Where state lives:

- Server room state lives in Redis keys managed by `server/src/utils/redis.ts`, with `server/src/utils/inMemoryStore.ts` as fallback when Redis is unavailable.
- Client room/game state is mostly in `client/src/context/RoomContext.tsx`.
- Client chat/system messages live in `client/src/context/MessagesContext.tsx`.
- Theme and fullscreen preferences live in Zustand stores in `client/src/store/themeStore.ts` and `client/src/store/fullscreenStore.ts`, both persisted to localStorage.
- Player identity is an anonymous `playerToken` plus profile JSON stored in localStorage by `client/src/utils/playerStorage.ts`.
- There are legacy Zustand stores in `client/src/store/gameStore.ts` and `client/src/store/socketStore.ts`, but the current main flow is context-driven, not Zustand-driven.

## 3. Full Request Lifecycle

Core feature traced here: joining an existing room from an invite link.

1. A user opens `/?roomId=abc123`. In `client/src/features/room/JoinGameForm.tsx`, the mount effect calls `getRoomIdFromURL()` from `client/src/utils/urlManager.ts`.
2. If a saved profile exists, `handleAutoJoin()` calls `socketService.connect()` and then emits `GameEvent.JOIN_ROOM` with:
   - `playerData`: `{ name, appearance }`
   - `language`: converted to the enum value the server expects, e.g. `"English"`
   - `roomId`: the URL room id
   - `isPrivate`: `false`
3. The Socket.IO client is created in `client/src/services/socket.ts`. During `initialize()`, it sends `auth: { playerToken: getPlayerToken() }` in the handshake.
4. On the server, `setupSocket()` in `server/src/socket/socketHandlers.ts` registers `socket.on(GameEvent.JOIN_ROOM, ...)`.
5. That handler validates:
   - `playerData` with `playerDataSchema`
   - `language` with `languageSchema`
   - `roomId` with `roomIdSchema`
     in `server/src/utils/validation.ts`.
6. If the user is joining an existing room, the handler calls `handleNewPlayerJoin(roomId, socket, io, playerValidation.data, langValidation.data)` from `server/src/game/roomController.ts`.
7. `handleNewPlayerJoin()` acquires a distributed room lock with `RedisLock.acquire(RedisLock.getRoomLockKey(roomId))` from `server/src/utils/redisLock.ts`, then loads the room with `getRedisRoom(roomId)`.
8. The function immediately puts the socket into the Socket.IO room with `socket.join(roomId)`.
9. It then decides whether this is:
   - a reconnection, by matching `playerToken` against `room.players[].playerToken`, or
   - a fresh join, by pushing a new `Player` object into `room.players`.
10. It persists the updated room with `setRedisRoom(roomId, room)`.
11. The server emits:

- `joinedRoom` back to the joining socket
- `playerJoined` to the room for fresh joins, or `joinedRoom` plus `player_reconnected` for reconnections

12. Back on the client:

- `useGameFlow()` in `client/src/hooks/useGameFlow.ts` handles `joinedRoom`, stores the `room`, updates the URL with `updateURLWithRoomId(room.roomId)`, and decides whether to show `Lobby` or `Game`
- `RoomContext` handles the same `joinedRoom` event in `client/src/context/RoomContext.tsx` and stores the authoritative room object plus chooser/timer state
- `MessagesContext` in `client/src/context/MessagesContext.tsx` listens for `playerJoined` and appends a system message
- `Lobby.tsx` listens for `playerJoined`, `playerLeft`, `joinedRoom`, `settingsChanged`, and host/vote events to keep its local presentation in sync

13. If the joined room is already mid-game, `handleNewPlayerJoin()` calls `handleInBetweenJoin()`, which emits `gameState` plus chooser/drawing timer data and the persisted `drawingData` history. `DrawingCanvas.tsx` replays that history when it receives `GameEvent.GAME_STATE`.

## 4. Auth Flow

Gameplay does not use JWT, sessions, OAuth, or cookies. It uses anonymous client-generated identity plus server-side Redis/in-memory bookkeeping.

Gameplay identity flow:

- `client/src/utils/playerStorage.ts` generates a UUID-like `playerToken` in `getPlayerToken()`.
- The token and profile are stored in localStorage under the key `skrible_player_data`.
- `client/src/services/socket.ts` includes the token in the Socket.IO handshake via `auth: { playerToken: getPlayerToken() }`.
- `server/src/socket/socketHandlers.ts` reads `socket.handshake.auth.playerToken`.
- `server/src/game/roomController.ts` stores that token on each `Player` as `playerToken`.
- `server/src/utils/reconnection.ts` writes `reconnection:${playerToken}` keys so the player can reconnect to the same room during the grace window.
- `server/src/utils/sessionManager.ts` keeps an in-memory `activeSessions` map, but `checkExistingSession()` is imported and never enforced in `setupSocket()`, so this is tracking, not access control.

Expiration and validation:

- The client rotates the token after 7 days based on `session.lastConnected` inside `getPlayerToken()`.
- The server does not cryptographically validate the token and does not expire it as an auth credential.
- The only server TTL tied to the token is reconnection data: `RECONNECTION_TTL_SECONDS` in `server/src/utils/reconnection.ts`.

What protects routes:

- There is no auth middleware for gameplay routes or socket events.
- Admin HTTP routes define an inline `requireAdmin` middleware in `server/src/routes/admin.ts` that checks `x-api-key` against `process.env.ADMIN_API_KEY`.
- Important: `setupAdminRoutes(app, io)` is called in `server/src/server.ts`, but the returned router is never mounted with `app.use("/api/admin", router)`. In the current server entry point, admin routes are defined in code but not actually reachable.

## 5. API Reference

### HTTP endpoints that are actually mounted by `server/src/server.ts`

| Method | Route                   | Auth Required | Request Body / Params                                | Response                                                                   | Description                                                                                                                    |
| ------ | ----------------------- | ------------- | ---------------------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `GET`  | `/`                     | No            | None                                                 | `{ message, version, status }`                                             | Basic server banner from `server/src/server.ts`.                                                                               |
| `GET`  | `/health`               | No            | None                                                 | `{ status, timestamp, uptime, redis, process, config, version }`           | Full health summary. Calls `getRedisHealth()` and reports process memory and config values.                                    |
| `GET`  | `/health/live`          | No            | None                                                 | `{ status: "alive", timestamp, uptime }`                                   | Liveness probe. No Redis check.                                                                                                |
| `GET`  | `/health/ready`         | No            | None                                                 | `{ status, timestamp, redis }` or `{ status: "not-ready", reason, redis }` | Readiness probe. Returns `200` if Redis is ready or in-memory fallback is active, else `503`.                                  |
| `GET`  | `/health/redis`         | No            | None                                                 | `{ status, timestamp, details }`                                           | Raw Redis health wrapper around `getRedisHealth()`.                                                                            |
| `GET`  | `/health/redis/history` | No            | Query: `limit`                                       | `{ status, timestamp, history, count }`                                    | Returns recent health checks collected by `server/src/utils/redisMonitoring.ts`.                                               |
| `GET`  | `/health/redis/stats`   | No            | None                                                 | `{ status, timestamp, stats }`                                             | Returns aggregate Redis health statistics from `getHealthStats()`.                                                             |
| `POST` | `/api/words`            | No            | `{ words: string }` where `words` is comma-separated | `{ success, message, stats, addedWords, duplicateWords }`                  | Reads `server/words/en.txt`, normalizes input to lowercase, removes duplicates, appends new English words, and reports counts. |
| `GET`  | `/api/words/stats`      | No            | None                                                 | `{ totalWords }`                                                           | Counts the current contents of `server/words/en.txt`.                                                                          |

### HTTP routes defined in code but not mounted by the current server

These are all in `server/src/routes/admin.ts`. They work in `server/src/__tests__/admin.test.ts` because the test mounts them manually with `app.use('/api/admin', setupAdminRoutes(...))`. `server/src/server.ts` does not.

| Method   | Route                           | Auth Required                  | Request Body / Params | Response                                            | Description                                                                                            |
| -------- | ------------------------------- | ------------------------------ | --------------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `GET`    | `/api/admin/`                   | No                             | None                  | `{ message, version, endpoints }`                   | Lists admin endpoints. Defined, not mounted.                                                           |
| `GET`    | `/api/admin/stats`              | `x-api-key` via `requireAdmin` | None                  | `{ server, connections, config, cache, antiCheat }` | Counts sockets, public rooms, players, games, cache stats, and anti-cheat stats. Defined, not mounted. |
| `GET`    | `/api/admin/rooms`              | `x-api-key`                    | None                  | `{ rooms, count }`                                  | Lists public rooms with player count, round, language, and creator. Defined, not mounted.              |
| `GET`    | `/api/admin/rooms/:roomId`      | `x-api-key`                    | Param: `roomId`       | `{ room }` or `404`                                 | Returns the full stored room JSON. Defined, not mounted.                                               |
| `DELETE` | `/api/admin/rooms/:roomId`      | `x-api-key`                    | Param: `roomId`       | `{ message }` or `404`                              | Emits `room_closed` and deletes the room from Redis/in-memory storage. Defined, not mounted.           |
| `GET`    | `/api/admin/metrics`            | `x-api-key`                    | None                  | Metrics JSON                                        | Returns `metrics.getMetrics()`. Defined, not mounted.                                                  |
| `GET`    | `/api/admin/anti-cheat`         | `x-api-key`                    | None                  | `{ stats, bannedIPs }`                              | Returns anti-cheat counters and ban list. Defined, not mounted.                                        |
| `POST`   | `/api/admin/anti-cheat/ban`     | `x-api-key`                    | `{ ip, reason? }`     | `{ message }`                                       | Adds the IP to `AntiCheat`’s in-memory `bannedIPs` set. Defined, not mounted.                          |
| `DELETE` | `/api/admin/anti-cheat/ban/:ip` | `x-api-key`                    | Param: `ip`           | `{ message }`                                       | Removes an IP from the in-memory ban set. Defined, not mounted.                                        |
| `POST`   | `/api/admin/broadcast`          | `x-api-key`                    | `{ message }`         | `{ message }`                                       | Emits `admin_broadcast` to all sockets. Defined, not mounted.                                          |
| `POST`   | `/api/admin/cache/clear`        | `x-api-key`                    | Optional `{ prefix }` | `{ message }`                                       | Clears cached entries by prefix using `cache.clearPrefix()`. Defined, not mounted.                     |

## 6. Database / Data Layer

There is no SQL database, ORM, or query builder.

The storage layer is:

- Redis via `ioredis` in `server/src/utils/redis.ts`
- Process-memory fallback in `server/src/utils/inMemoryStore.ts`
- A short-lived in-process room cache in `server/src/utils/roomCache.ts`

### Stored structures

#### Room JSON

Defined in `server/src/types/index.ts` as `Room`:

- `roomId: string`
- `creator: string | null`
- `players: Player[]`
- `gameState: GameState`
- `settings: Settings`
- `isPrivate: boolean`
- `vote_kickers: [string, string[]][]` (legacy)
- `activeVoteKick?: { targetPlayerId, initiatorPlayerId, votes, startedAt }`

#### Player

- `name: string`
- `appearance: [number, number, number]`
- `playerId: string` (this is the current Socket.IO socket id)
- `playerToken?: string` (anonymous reconnect identity)
- `score: number`
- `guessed: boolean`
- `guessedAt: Date | null`
- `lastSeenAt?: Date`

#### GameState

- `currentRound: number`
- `drawingData: any[]`
- `guessedWords: string[]`
- `word: string`
- `currentPlayer: number` (index into `room.players`)
- `hintLetters: { index, letter }[]`
- `roomState: RoomState`
- `timerStartedAt: Date`
- `phaseEndsAtMs?: number`
- `phaseDurationSec?: number`
- `wordChoices?: string[]`
- `isRoundEnding?: boolean`

#### Settings

- `players: number`
- `drawTime: number`
- `rounds: number`
- `onlyCustomWords: boolean`
- `customWords: string[]`
- `language: Languages`
- `wordCount: number`
- `hints: number`

### Redis key model

`server/src/utils/redis.ts` uses these key shapes:

- Private rooms: `room:${roomId}`
- Public rooms: `publicRoom:${roomId}`
- Reconnection data: `reconnection:${playerToken}` in `server/src/utils/reconnection.ts`
- AFK timestamps: `afk:${roomId}:${playerId}` in `server/src/utils/afkCleanup.ts`
- General cache keys: `cache:${key}` or `cache:${prefix}:${key}` in `server/src/utils/cache.ts`
- Distributed room locks: `room:lock:${roomId}` in `server/src/utils/redisLock.ts`

### Relationships

- One room contains many players.
- `gameState.currentPlayer` is an array index, not a foreign key. If player order changes unexpectedly, turn logic breaks.
- Vote-kick state is embedded inside the room object, not stored separately.
- Drawing history is embedded in `room.gameState.drawingData`, not in a dedicated collection.

### TTLs / constraints / behavior

- Rooms are stored with `SETEX` using `ROOM_TTL_SECONDS`.
- Reconnection records are stored with `SETEX` using `RECONNECTION_TTL_SECONDS`.
- AFK activity keys are stored with `AFK_TIMEOUT_SECONDS + 60`.
- Public room discovery scans Redis by prefix; there are no secondary indexes.
- Validation rules are in `server/src/utils/validation.ts`, not enforced by a schema database.

### File-backed words

- Default multilingual word lists live in `server/words/*.txt`.
- `server/src/utils/word.ts` loads the correct language file for gameplay.
- `server/src/routes/words.ts` only writes to `server/words/en.txt`, so the word submission UI affects English only.

## 7. Client Architecture

Framework and build tool:

- React 18 + Vite 5
- Routing via `react-router-dom` in `client/src/app/main.tsx`
- PWA support configured in `client/vite.config.ts` and `client/public/sw-custom.js`

### Routes

Defined in `client/src/app/main.tsx`:

- `/` -> `client/src/app/App.tsx`
- `/leaderboard` -> `client/src/features/game/Leaderboard.tsx`
- `/add-words` -> `client/src/features/room/AddWords.tsx`
- `/how-to-play` -> `client/src/pages/HowToPlay.tsx`
- `/faq` -> `client/src/pages/FAQ.tsx`
- `/about` -> `client/src/pages/About.tsx`

### State management

Active state sources:

- `RoomProvider` in `client/src/context/RoomContext.tsx`: room object, current player, room phase, chooser state, hint state, muted players, server-authoritative timers
- `MessagesContext` in `client/src/context/MessagesContext.tsx`: chat/system message feed
- `useGameFlow()` in `client/src/hooks/useGameFlow.ts`: top-level screen switching between home, lobby, and game
- Zustand:
  - `themeStore.ts` is used via `useTheme()` and `ThemeToggle`
  - `fullscreenStore.ts` is used by `Header.tsx`, `GameHeader.tsx`, and `SettingsModal.tsx`

Present but mostly legacy / not on the current main path:

- `client/src/store/gameStore.ts`
- `client/src/store/socketStore.ts`
- components such as `ChatSystem.tsx`, `GuessInput.tsx`, `Toolbar.tsx`, `PlayersList.tsx`, `Scoreboard.tsx`, and `WordSelectionOverlay.tsx`

### API calls and socket calls

- Socket connection and emit/listener helpers live in `client/src/services/socket.ts`.
- The only direct HTTP fetch in the current client source tree is `AddWords.tsx`, which posts to `POST /api/words`.
- Core gameplay actions use `socketService.emit()` or `socket.emit()`:
  - `JoinGameForm.tsx` -> `joinRoom`
  - `Lobby.tsx` -> `startGame`, `leaveRoom`, `voteKick`, `voteKickCast`
  - `Overlay/WordSelector.tsx` -> `wordSelect`
  - `DrawingCanvas.tsx` -> `draw`, `clear`
  - `Chat.tsx` / lobby chat in `App.tsx` -> `guess`

### Key components

- `client/src/app/App.tsx`: chooses between `JoinGameForm`, `Lobby`, and `Game` based on `useGameFlow()`.
- `client/src/features/room/JoinGameForm.tsx`: collects name/avatar/language, restores saved profile, reads `roomId` from the URL, and emits `joinRoom`.
- `client/src/features/room/Lobby.tsx`: shows players, host controls, invite link, room settings modal, and vote-kick modal.
- `client/src/features/game/Game.tsx`: desktop/mobile layout wrapper for the active game.
- `client/src/features/game/GameHeader.tsx`: renders the server-authoritative phase timer and the current word/hints.
- `client/src/features/game/GameCanvas.tsx`: decides whether drawing is allowed by checking `myTurn` and `roomState === DRAWING`.
- `client/src/features/game/DrawingCanvas.tsx`: actual canvas, batching of draw events, fill/undo/redo snapshots, and replay of `drawingData` after reconnect.
- `client/src/features/chat/Chat.tsx`: chat UI and guess sender.
- `client/src/features/player/PlayerScores.tsx`: leaderboard plus vote-kick entry points.
- `client/src/features/game/OverlayContent.tsx`: choose-word overlay, waiting overlay, winner overlay, and word reveal screen.
- `client/src/features/game/Overlay/WordSelector.tsx`: active chooser UI; emits the chosen word string with `GameEvent.WORD_SELECT`.
- `client/src/features/game/GameSettingsPanel.tsx`: host-only settings editor; sends one `changeSettings` socket event per field.
- `client/src/features/room/AddWords.tsx`: the only built-in REST client; posts comma-separated words to `/api/words`.

## 8. Server Architecture

Entry point:

- `server/src/server.ts`

What it sets up:

- Express HTTP server
- Socket.IO server with Redis adapter support
- CORS
- health endpoints
- audio proxy endpoints
- `/api/words`
- reconnection cleanup worker
- AFK cleanup worker
- Redis health monitoring worker
- command-line stdin commands via `setupCommandLine()`

### HTTP middleware stack in order

In `server/src/server.ts`:

1. `cors(...)` with dynamic whitelist from `getAllowedOrigins()`
2. `express.json({ limit: "10kb" })`
3. `express.urlencoded({ extended: true, limit: "10kb" })`

Notably absent from the running server:

- `helmet` is installed but not used
- `metricsMiddleware` exists in `server/src/utils/metrics.ts` but is not mounted
- `errorHandler` and `notFoundHandler` exist in `server/src/utils/errors.ts` but are not mounted

### Route organization

- `server/src/server.ts`: root, health, and audio routes
- `server/src/routes/words.ts`: mounted at `/api/words`
- `server/src/routes/admin.ts`: returns an Express router, but `server.ts` never mounts it

### Socket architecture

`server/src/socket/socketHandlers.ts` is the primary runtime surface. Important handlers:

- `joinRoom`
- `startGame`
- `draw`
- `clear`
- `undo`
- `redo`
- `guess`
- `wordSelect`
- `changeSettings`
- `voteKick`
- `voteKickCast`
- `leaveRoom`
- `disconnecting`
- `reconnect_request`
- `voiceSignal`
- `voiceUserJoined`
- `voiceUserLeft`
- `voiceUserMuted`
- `voiceUserUnmuted`
- internal `heartbeat`
- internal `time_sync`

The game logic behind those socket events lives in `server/src/game/roomController.ts`.

### Background jobs / timers

- `startReconnectionCleanup(io)` in `server/src/utils/reconnectionCleanup.ts`
  - every 5 seconds, removes players whose reconnection grace period expired
- `startAfkCleanup(io)` in `server/src/utils/afkCleanup.ts`
  - every `AFK_CHECK_INTERVAL_SECONDS`, removes idle players and deletes empty public rooms
- `startRedisHealthMonitoring(30000)` in `server/src/utils/redisMonitoring.ts`
- `socketHandlers.ts` also has process-wide intervals for:
  - socket rate-limit cleanup every 60 seconds
  - stale heartbeat cleanup every 10 seconds
- `roomCache.ts`, `antiCheat.ts`, `inMemoryStore.ts`, and `cache.ts` each maintain their own cleanup intervals

### Error handling strategy

- HTTP route handlers in `routes/words.ts` and `routes/admin.ts` use `asyncHandler()`.
- Most Socket.IO handlers catch errors inline and emit `"error"` messages directly.
- `handleSocketError()` exists in `server/src/utils/errors.ts` but is not used by the current socket handlers.
- Because `errorHandler()` is not mounted in `server.ts`, Express falls back to its default error handling for uncaught HTTP errors.

## 9. Environment Variables

### Variables supported by the code

| Variable                       | Which Side | Required                                          | What It Does                                                                                        | What Breaks Without It                                                                                                                                          |
| ------------------------------ | ---------- | ------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `VITE_SERVER_URL`              | Client     | Yes in practice                                   | Base URL for Socket.IO and `POST /api/words` in `client/src/services/socket.ts` and `AddWords.tsx`. | The client points at the wrong backend. The checked-in `client/.env` value is not a valid URL, so local dev needs a real value such as `http://localhost:8000`. |
| `NODE_ENV`                     | Server     | No, has default                                   | Controls words path logic, logging format, and CORS helper behavior.                                | Nothing immediate; defaults to `development`.                                                                                                                   |
| `PORT`                         | Server     | No, has default                                   | HTTP/Socket.IO listen port in `server/src/server.ts`.                                               | Nothing immediate; defaults to `8000`.                                                                                                                          |
| `REDIS_URL`                    | Server     | Yes                                               | Connection string for Redis in `server/src/utils/redis.ts`.                                         | Server exits during env validation if it is missing or not a valid URL.                                                                                         |
| `REDIS_PASSWORD`               | Server     | No                                                | Declared in `server/src/config/env.ts`.                                                             | Nothing currently. It is parsed but not used by `utils/redis.ts`.                                                                                               |
| `REDIS_DB`                     | Server     | No                                                | Declared in `server/src/config/env.ts`.                                                             | Nothing currently. It is parsed but not used by `utils/redis.ts`.                                                                                               |
| `CLIENT_URL`                   | Server     | No                                                | Declared as the primary client URL.                                                                 | Nothing currently; CORS uses `ALLOWED_ORIGINS`, not `CLIENT_URL`.                                                                                               |
| `ALLOWED_ORIGINS`              | Server     | No, has default                                   | Comma-separated CORS allowlist used by both Express and Socket.IO.                                  | Requests from the frontend origin get blocked by CORS if the origin is not included.                                                                            |
| `RATE_LIMIT_WINDOW_MS`         | Server     | No, has default                                   | Declared in env schema.                                                                             | Nothing currently; socket rate limits are hard-coded in `socketHandlers.ts`, not read from config.                                                              |
| `RATE_LIMIT_MAX_REQUESTS`      | Server     | No, has default                                   | Declared in env schema.                                                                             | Nothing currently; same reason as above.                                                                                                                        |
| `MAX_PLAYERS_PER_ROOM`         | Server     | No, has default                                   | Upper bound used by validation and health reporting.                                                | Join/settings validation becomes less strict only if the default is used.                                                                                       |
| `MAX_CUSTOM_WORDS`             | Server     | No, has default                                   | Validation limit for custom word arrays.                                                            | Validation falls back to default `100`.                                                                                                                         |
| `MAX_WORD_LENGTH`              | Server     | No, has default                                   | Validation limit for custom words.                                                                  | Validation falls back to default `50`.                                                                                                                          |
| `ROOM_TTL_SECONDS`             | Server     | No, has default                                   | Redis/in-memory room expiration window.                                                             | Room TTL falls back to default `3600`.                                                                                                                          |
| `MAX_NAME_LENGTH`              | Server     | No, has default                                   | Validation limit for player names.                                                                  | Validation falls back to default `20`.                                                                                                                          |
| `MIN_NAME_LENGTH`              | Server     | No, has default                                   | Validation lower bound for player names.                                                            | Validation falls back to default `1`.                                                                                                                           |
| `AFK_TIMEOUT_SECONDS`          | Server     | No, has default                                   | Idle timeout used by `afkCleanup.ts`.                                                               | AFK cleanup falls back to default `300`.                                                                                                                        |
| `AFK_CHECK_INTERVAL_SECONDS`   | Server     | No, has default                                   | Interval for AFK scanning.                                                                          | AFK cleanup falls back to default `60`.                                                                                                                         |
| `RECONNECTION_TTL_SECONDS`     | Server     | No, has default                                   | TTL for `reconnection:*` Redis keys.                                                                | Reconnect cleanup falls back to default `10`.                                                                                                                   |
| `RECONNECTION_TIMEOUT_SECONDS` | Server     | No, has default                                   | Grace period before a disconnected player is removed.                                               | Reconnect cleanup falls back to default `5`.                                                                                                                    |
| `SENTRY_DSN`                   | Server     | No                                                | Declared in env schema.                                                                             | Nothing currently; there is no Sentry integration code.                                                                                                         |
| `LOG_LEVEL`                    | Server     | No, has default                                   | Winston log level in `server/src/config/logger.ts`.                                                 | Logging falls back to `info`.                                                                                                                                   |
| `ADMIN_API_KEY`                | Server     | Optional, but required for protected admin routes | Compared against `x-api-key` by `requireAdmin` in `server/src/routes/admin.ts`.                     | Protected admin routes return `403` even if manually mounted.                                                                                                   |

### Variables currently present in the checked-in `.env` files

`server/.env` currently defines:

- `NODE_ENV`
- `REDIS_URL`
- `REDIS_DB`
- `CLIENT_URL`
- `ALLOWED_ORIGINS`
- `RATE_LIMIT_WINDOW_MS`
- `RATE_LIMIT_MAX_REQUESTS`
- `MAX_PLAYERS_PER_ROOM`
- `MAX_CUSTOM_WORDS`
- `MAX_WORD_LENGTH`
- `ROOM_TTL_SECONDS`
- `MAX_NAME_LENGTH`
- `MIN_NAME_LENGTH`

`client/.env` currently defines:

- `VITE_SERVER_URL`

## 10. Local Setup

### Prerequisites

- Node.js 18+; Node 20 LTS is the safest choice because the server uses global `fetch`
- npm
- Redis is recommended but not strictly required at runtime because the server falls back to in-memory storage if Redis cannot connect

### Server setup

```bash
cd server
npm install
```

Create `server/.env` with at least:

```env
NODE_ENV=development
PORT=8000
REDIS_URL=redis://localhost:6379
ALLOWED_ORIGINS=http://localhost:5173
```

Recommended extra local values:

```env
ROOM_TTL_SECONDS=3600
AFK_TIMEOUT_SECONDS=300
AFK_CHECK_INTERVAL_SECONDS=60
RECONNECTION_TIMEOUT_SECONDS=5
RECONNECTION_TTL_SECONDS=10
LOG_LEVEL=info
```

Notes:

- `REDIS_URL` must exist and be a valid URL, even if Redis is not actually running.
- If Redis is down, `server/src/utils/redis.ts` logs the failure and switches to `inMemoryStore`. That is fine for single-process local dev, but rooms disappear on server restart and multi-instance behavior does not work.

Start the server:

```bash
npm run dev
```

The backend listens on `http://localhost:8000` unless `PORT` is changed.

### Client setup

```bash
cd ../client
npm install
```

Create `client/.env` with:

```env
VITE_SERVER_URL=http://localhost:8000
```

Start the client:

```bash
npm run dev
```

Vite serves the app on `http://localhost:5173` by default.

### What you should see

- Opening `http://localhost:5173` shows the `JoinGameForm` screen from `client/src/features/room/JoinGameForm.tsx`
- Entering a name and clicking `Play Now` emits `joinRoom`
- If two browser tabs join the same room, the host can click `START GAME` in `Lobby.tsx`
- `GET http://localhost:8000/health` should return a JSON health document

### Optional verification

```bash
cd server
npm test
```

The existing tests cover admin-route behavior, scoring constants, anti-cheat helpers, and validation helpers. They do not cover the main Socket.IO gameplay path.

- The app has two overlapping client-side room sources of truth. `App.tsx` renders based on `useGameFlow()` state, while most gameplay components read `RoomContext`. They usually track the same room, but they are separate state systems.
- `useGameFlow()` listens to `GameEvent.PLAYER_LEFT` in `client/src/hooks/useGameFlow.ts` and clears the top-level `room` without checking which player left. That means any `playerLeft` event can collapse the UI back to the home screen. This is one of the first places to inspect if the app appears to “randomly leave” a room.
- Admin routes are not mounted by the real server entry point. `server/src/routes/admin.ts` is implemented and tested, but `server/src/server.ts` never does `app.use("/api/admin", router)`.
- `server/src/utils/errors.ts` contains `errorHandler()` and `notFoundHandler()`, but `server.ts` never registers them. Most HTTP errors are handled manually; unhandled Express errors do not get the custom JSON format.
- `metricsMiddleware()` is implemented in `server/src/utils/metrics.ts` but not mounted. Metrics only move where code calls `GameMetrics.*` directly.
- Gameplay “auth” is identity, not authorization. Any client can mint a new `playerToken`; the token exists to reconnect the same anonymous player, not to prove account ownership.
- `playerToken` expiry is enforced only on the client in `getPlayerToken()`. The server does not reject old tokens.
- `disconnecting` is intentional. `GameEvent.DISCONNECT` is mapped to `"disconnecting"` in both client and server types so the server can still inspect `socket.rooms` before the room membership disappears.
- `currentPlayer` is an array index into `room.players`. A lot of the “CRITICAL FIX” code in `roomController.ts` exists to stop this index from drifting out of bounds when players leave or reconnect.
- `handleNewPlayerJoin()` relies on `RedisLock` to serialize concurrent joins. Without that lock, multiple simultaneous joins would overwrite each other because the room object is read-modify-written as one JSON blob.
- `RoomContext` explicitly hydrates chooser state from `room.gameState.wordChoices` on `joinedRoom` and `gameState`. This is why `roomController.nextRound()` persists `wordChoices`, `phaseDurationSec`, and `phaseEndsAtMs` instead of keeping them only in timers.
- `DrawingCanvas.tsx` sends normal brush strokes as batched normalized points, but fill/undo/redo send full PNG canvas snapshots. That keeps remote canvases visually exact, but it also means those operations are much heavier than normal line drawing.
- `server/src/routes/words.ts` only appends to `server/words/en.txt`. It does not add words to Spanish/French/etc., even though the gameplay word loader supports all languages in `server/words/*.txt`.
- `JoinGameForm.tsx` converts language keys like `en` to enum values like `"English"` before the initial `joinRoom` emit because the server validates against enum values, not keys. Later settings changes do not use the same validation path, so language values in rooms can be either codes or enum strings.
- The server still has voice-signaling handlers (`voiceSignal`, `voiceUserJoined`, `voiceAddPeer`, etc.) and the client still ships `simple-peer` and microphone helpers, but the current rendered UI does not contain an active peer-creation flow. Treat the voice feature as partial/inactive until that path is reconnected.
- `client/src/store/gameStore.ts` and several game components (`ChatSystem.tsx`, `PlayersList.tsx`, `Scoreboard.tsx`, `GameTimer.tsx`, `WordSelectionOverlay.tsx`) look like a second UI architecture. They are not the main live path rendered by `App.tsx -> Game.tsx`.
- The static content pages are stale in places. For example, `HowToPlay.tsx`, `FAQ.tsx`, and `About.tsx` describe voice chat and 80-second rounds, while the actual default runtime settings in `server/src/constants.ts` are `drawTime: 60`, `rounds: 5`, `players: 8`, and the active client uses text-chat guessing.
- The repo currently includes real `.env` files, including a Redis URL in `server/.env`. Treat that as sensitive configuration and avoid keeping secrets in version control going forward.
