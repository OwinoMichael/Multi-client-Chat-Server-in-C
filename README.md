# Poll-Based TCP Chat Server in C

A scalable multi-client TCP chat server written in C using the Unix `poll()` system call.

This project demonstrates event-driven network programming and shows how to handle many simultaneous client connections in a single process without using `fork()` or threads.

---

## Overview

This server:

- Listens for incoming TCP connections on port `9034`
- Accepts multiple clients
- Monitors all sockets using `poll()`
- Receives messages from clients
- Broadcasts each message to all other connected clients
- Detects client disconnects and removes them from the polling set
- Dynamically resizes the `pollfd` array using `realloc()`

This architecture is similar to the core event-driven model used by servers such as [NGINX](https://nginx.org?utm_source=chatgpt.com), [Redis](https://redis.io?utm_source=chatgpt.com), and [Node.js](https://nodejs.org?utm_source=chatgpt.com).

---

## Learning Objectives

This project teaches:

- TCP socket programming
- `getaddrinfo()`
- `socket()`, `bind()`, `listen()`, and `accept()`
- `poll()` for I/O multiplexing
- Dynamic memory management with `malloc()` and `realloc()`
- Broadcasting messages to multiple clients
- Handling client disconnects
- Event-driven server design

---

## How `poll()` Works

Instead of creating one process per client with `fork()`, the server maintains a list of file descriptors:

- The listening socket
- All connected client sockets

The server blocks in:

```c
poll(pfds, fd_count, -1);