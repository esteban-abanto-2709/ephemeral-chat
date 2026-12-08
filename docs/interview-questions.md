# Interview questions

Questions this project invites, and where the answer lives in the code.
From the portfolio audit of 2026-11-12.

| Question | Where the answer is |
| --- | --- |
| Why no database? | `docs/product-vision.md`; the maps in `registry.go` |
| What happens to a slow client? | `push` in `client.go`; `each` and `drop` in `room.go` |
| Why is the mailbox never closed? | `disconnect` and `close` in `client.go` |
| How do you avoid a deadlock? | `reach` in `registry.go` and `post` in `room.go`: registry, room, client |
| How do you bound memory? | `transit.go`, `pending` in `client.go`, `uploads` in `main.go` |
| What if someone joins as the room expires? | `close` and `Join` in `room.go`; `drop` in `registry.go` |
| How do you test a one-minute rule? | `synctest` in `room_test.go` and `registry_test.go` |
| Can a quote be forged, or a script hidden in a file? | The `Reply` check in `post`; `NewFile` in `room.go` |
| Why two goroutines per connection? | `connect` in `main.go` |
| What happens on a deploy? | `main` in `main.go`: `Shutdown`, and the sockets are cut |
| How would you scale to two instances? | Not without a message bus; it is a decision, and worth saying so |
| What does the server see? | Everything in clear text; RM-014 |
| How much did the AI write? | Be ready to explain any row above from memory |
