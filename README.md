# Concurrent FTP Server

A multi-client FTP server written in C that handles multiple clients at the same time using POSIX threads and TCP sockets.

## Tech Stack
- C
- Socket Programming (TCP)
- POSIX Threads (pthreads)
- Linux

## Features
- Multiple clients can connect and transfer files concurrently
- Each client is handled in its own thread
- Built directly on TCP sockets — no external libraries

## How It Works
The server listens on a port, accepts incoming client connections, and spawns a new thread for every client so transfers run in parallel without blocking each other.

## Getting Started
1. Clone the repository
2. Compile with gcc and pthread support: gcc server.c -o server -lpthread
3. Run the server: ./server
4. Connect with an FTP client

## Author
Chand Pathan — Computer Engineering student (2027), Pune
- GitHub: https://github.com/chandapsarpathan
- LinkedIn: https://www.linkedin.com/in/chand-pathan
