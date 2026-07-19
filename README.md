# Multithreaded TCP Chat Server (C)

A multithreaded chat server built from scratch in C, using raw
POSIX sockets and pthreads. Multiple clients can connect
simultaneously and broadcast messages to each other in real time.

## Overview

This server accepts incoming TCP connections and spawns a dedicated
thread per client, allowing many clients to communicate
concurrently without blocking one another. Messages sent by any
client are broadcast to all other connected clients, with shared
state protected by a mutex to prevent race conditions.

## Design

| Component | Purpose |
|---|---|
| `socket()`, `bind()`, `listen()`, `accept()` | Core POSIX socket setup for accepting TCP connections |
| `pthread_create()` per client | Each connected client is handled on its own thread, so one slow/blocked client doesn't stall the others |
| `clients[]` array + `clients_mutex` | Shared list of connected clients, protected by a mutex so concurrent connect/disconnect/broadcast operations don't corrupt state |
| `broadcast_message()` | Sends a message to every connected client except the sender |
| `recv()` loop per thread | Reads incoming data from a client until disconnect, then cleans up (closes socket, frees memory, removes from client list) |

## Build & Run

Requires `gcc` and POSIX threads (standard on any Linux environment,
including GitHub Codespaces).

```bash
gcc server.c -o server -lpthread
./server
```

The server listens on port `8080` by default.

### Testing with multiple clients

Open several terminals and connect using `netcat`:

```bash
nc localhost 8080
```

Type a message in any client terminal and press Enter — it will be
broadcast to all other connected clients' terminals.

## What I learned / debugged

- **Thread-per-connection model** — using `pthread_create()` per
  client is a simple, well-understood concurrency model for
  moderate client counts. It trades some memory/thread overhead for
  much simpler code than an event-driven (`epoll`/`select`) design.
- **Mutex-protected shared state** — since multiple client threads
  read/write the shared `clients[]` array concurrently (on
  connect, disconnect, and broadcast), a mutex is required to avoid
  race conditions where two threads modify the array at the same
  time.
- **Graceful client cleanup** — each thread detects disconnection
  via `recv()` returning ≤ 0, then closes its socket, frees its
  allocated memory, and removes itself from the shared client list,
  avoiding memory leaks or stale references.

## Possible extensions

- Add usernames instead of numeric client IDs
- Support a UDP mode alongside TCP
- Replace the thread-per-client model with `epoll` for higher
  scalability
- Add a simple length-prefixed message protocol instead of raw text