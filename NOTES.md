# Notes

Team: Dilnaz Boribayeva, Denis Gul

**How to run my image:** `compose.yml` starts three copies of it:

```bash
IMAGE=ghcr.io/dg-2502/lab2:ef53402b2a8489899fa646d633603633af2fc4dd docker compose up -d
curl -X POST localhost:8001/say -d '{"text": "hi"}'
curl localhost:8003/log
```

node-a, node-b and node-c listen on ports 8001, 8002 and 8003.

**One design decision and why:** Chat messages, store versions, transfers and snapshot markers all go through one
FIFO channel per peer: a queue and one background thread. The thread sends one message, repeats it until the peer
confirms it (timeout 1 second), and only then takes the next one. The client never waits for this. Every chat message
and transfer has a unique id, so the receiver ignores a repeated one when only the confirmation was lost. Together this gives "exactly once".
The Chandy-Lamport snapshot also needs this order: a marker must not overtake money that was sent before it.
The price is that one slow message delays all later messages to the same peer.

**One bug I had, how I found it, and a link to the commit that fixed it:** A request with invalid JSON, for
example `hello` sent to `POST /say`, got no answer at all. We found it by sending wrong input with curl: it printed
"Empty reply from server". The reason: `json.loads` raised an error in `body()` and nobody caught it. Now the node
answers 400. Fix: https://github.com/DG-2502/lab2/commit/ef53402b2a8489899fa646d633603633af2fc4dd
