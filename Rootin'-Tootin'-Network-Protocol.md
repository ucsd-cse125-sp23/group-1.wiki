Our network protocol is built on top of Rust's `TCPStream`. It works as follows:

1. Server listens on port
2. Clients connect
3. Server sends each client its ID
4. Game starts
5. Client sends input JSON
6. Server sends game state JSON

The server sends each client its ID so the client knows which entity to render from.

Packets are laid out as follows:
| 4b | message length - 4 b |
--- | --- |
| message length | JSON payload |