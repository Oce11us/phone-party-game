# Phone Party

A browser hosted multiplayer party game. One shared screen shows the game while each player uses their phone as a private controller. No app install or player account is needed for the first version.

## First playable idea: Quiz & Multiply

Each round, players privately choose a score multiplier, then answer a short question before the timer ends. Correct answers earn points multiplied by the chosen value; incorrect answers lose the chosen stake. The shared screen reveals the round results and scoreboard.

The multiplier mechanic is a starting point, not a final game design. Keep the room, lobby, controller, and round flow reusable so other minigames can be added later.

## Player flow

1. The host opens the game on a laptop, tablet, or TV browser and creates a room.
2. The shared screen shows a short join code and QR code.
3. Players scan the QR code or enter the code on their phones, choose a nickname, and join the lobby.
4. The host starts the game when everyone is ready.
5. Phones show the current private choices and answer controls; the shared screen shows the round, timer, reveal, and scoreboard.
6. The room ends with a winner and a rematch option.

## MVP scope

- One room host and 2–8 players.
- Guest join by room code or QR link; no sign-in.
- One shared display and a mobile friendly controller page.
- One short quiz mode with multiplier choice, a server timed round, answer reveal, and scores.
- Reconnect to an active seat after a refresh or brief network drop.
- Host can start, pause, and end a room.
- Rooms expire after inactivity; no long term player profiles or chat.

## System shape

```text
Shared screen ──┐
                ├── WebSocket ── Room coordinator ── Authoritative game state
Phone clients ──┘
```

- **Shared screen:** renders the lobby, questions, timer, results, and leaderboard. It is a display, not the source of truth.
- **Phone controller:** sends intentional player actions such as `join_room`, `choose_multiplier`, `submit_answer`, and `ready`.
- **Room coordinator:** validates actions, owns the round state machine and server deadline, calculates scores, and broadcasts updates.
- **Room state:** starts in memory for local development. A production deployment needs shared or durable state if room connections can land on different server instances.

The current wedding site uses Vercel for static hosting. The game frontend can use the same host. For realtime play, compare Vercel WebSocket Functions plus shared room state with a per room coordinator such as Cloudflare Durable Objects before choosing the deployment path.

## Important edge cases

| Case | Initial handling |
| --- | --- |
| Duplicate or late answer | Server accepts one answer per player and rejects actions after the round deadline. |
| Simultaneous joins for the last seat | Assign seats atomically so two requests cannot take the same slot. |
| Refresh or dropped connection | Rejoin using a short lived seat token and send the current room snapshot. |
| Host disconnect | Pause the room and allow the host to resume; add host transfer later. |
| Duplicate network message | Include an action ID and make processing idempotent. |
| Guessable room codes or spam joins | Use random codes, rate limit join attempts, validate payloads, and expire inactive rooms. |
| Unfair timer or client side score edits | Server owns time, round phase, answer validation, and score calculation. |
| Server restart | Accept loss for the local prototype; add durable room snapshots before public sessions. |

## Build milestones

1. **Single browser prototype:** build the lobby, one round, reveal, and scoreboard using mocked players.
2. **Room codes:** create and join rooms from separate browser tabs; add the QR link.
3. **Realtime transport:** send player actions to the room coordinator and broadcast state changes.
4. **Fair game rules:** move timers, accepted answers, multipliers, and score calculation to the server.
5. **Recovery:** test refresh, reconnect, duplicate submissions, host loss, and room expiration.
6. **Scale experiment:** run many rooms, measure messages and latency, then simulate a slow or unavailable coordinator.

## Decisions to make together

- Is the first game definitely a quiz, or should it be drawing, bluffing, or another party mechanic?
- Is the shared screen a TV/laptop only, or should one phone be able to host and display the game too?
- Should rounds be cooperative, competitive, or support both team and solo modes?
- What should an incorrect multiplier wager cost?
- Is a stable internet connection assumed, or should nearby players be able to host locally?

## Learning goals

WebSockets, room based routing, server authoritative state, state machines, reconnection, idempotency, concurrency control, rate limiting, load balancing across rooms, durable state, and latency measurement.
