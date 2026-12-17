# HTTP Server

A multi-threaded HTTP server rewritten in Rust from python (stdlib only), with a Python client for testing. 

2 different implementations of an HTTP server

## Rust version 
- Implemented a ThreadPool to limit concurrent connections to 4
- Utilised Mutex

## Python
- Used sockets library to establish TCP connection
- Used async multithreading for unlimited concurrent connections
- Implemented a client that sends HTTP GET messages


## Run the server

```bash
cargo run
```

## Run the client in a separate terminal

```bash
python client.py <HOST> <PORT> <FILENAME> [CLIENTNAME] [DELAY(seconds)]
```


## What I learnt
- Socket programming
- Concurrency concepts such as async, multithreading, Mutex, ThreadPool, Locks
- TCP, HTTP methods and error handling
