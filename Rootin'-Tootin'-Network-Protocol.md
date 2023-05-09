Our network protocol is built on top of Rust's `TCPStream`. It works as follows:

1. Server blocks for first connection
2. First client connects
3. Server polls for more connections
4. For each additional client, send update to other clients
5. Clients can send "ready" updates which will be broadcast to other clients
6. When all clients are ready, server sends ready message

## Client Pseudocode
```
connect to server
while game hasn't started:
  check for server update (nonblocking)
  if there's new data:
    break if game started
    update lobby info
  render frame

<game loop>
```

## Server Pseudocode
```
create thread: while game hasn't started:
  poll for connections
  send lobby state to players on join

while not all players are ready:
  listen for client ready/unready
pass message to polling thread
```

On each connection, the server sends each client its ID as a single byte.

Packets are laid out as follows:
| 0-3 | 4-n|
--- | --- |
| message length | JSON payload |

There are two specifications of JSON: Lobby Payload and Game State.