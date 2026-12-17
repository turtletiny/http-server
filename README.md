# HTTP Server

A multi-threaded HTTP server rewritten in Rust from python (stdlib only), with a Python client for testing. 

The server listens on `127.0.0.1:7878` and uses a fixed-size thread pool (4 workers) to handle connections concurrently.


## Run the server

```bash
cargo run
```

The server shuts down gracefully after handling two requests (`.take(2)` in `src/main.rs`). Remove it to serve forever.

## Test it

With `curl`:

```bash
curl http://127.0.0.1:7878/
```

Or with the Python client in a separate terminal:

```bash
python client.py <HOST> <PORT> <FILENAME> [CLIENTNAME] [DELAY(seconds)]
```


## What I learnt

- Multi-threading / concurrency (thread pools, channels, `Arc<Mutex<_>>`)
- TCP and HTTP
- Formatting HTTP messages: GET, 200 OK, 404 Not Found
- Graceful shutdown via `Drop`
