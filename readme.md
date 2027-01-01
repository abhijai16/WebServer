# Java Web Server · TCP concurrency lab

What happens when ten clients connect to one server? This project implements the same one-line TCP exchange three ways in Java. The only thing you need to change between experiments is which server you start.

[Run locally](#run-locally) · [Compare the servers](#compare-the-servers) · [Try ten clients](#try-ten-clients-against-each-server) · [MIT](LICENSE)

## Compare the servers

| Implementation | Who handles the socket? | What happens while a client is slow? |
| --- | --- | --- |
| [SingleThreaded](SingleThreaded/Server.java) | The thread that accepts connections | It waits for a line before accepting another client. |
| [MultiThreaded](MultiThreaded/Server.java) | A new thread for each accepted connection | The accept loop continues, but each waiting client occupies a thread. |
| [ThreadPool](ThreadPool/Server.java) | One of three reusable workers | Extra tasks wait in a queue. Each worker uses a 10-second socket read timeout. |

All three listen on **TCP port 8010**. They read one UTF-8 line, send a reply and close the connection. They do not parse HTTP requests or serve web pages. Use the included Java clients to try them.

## Run locally

Use a **JDK 17 or newer** with `java` and `javac` on your path. No build tool or third-party library is required.

```sh
git clone https://github.com/abhijai16/WebServer.git
cd WebServer
javac -encoding UTF-8 -d out/single SingleThreaded/Server.java SingleThreaded/Client.java
javac -encoding UTF-8 -d out/multi MultiThreaded/Server.java MultiThreaded/Client.java
javac -encoding UTF-8 -d out/pool ThreadPool/Server.java ThreadPool/Client.java
```

The single-threaded and pool examples both define `Server` and `Client` in the default package. Separate output directories keep the class files from overwriting one another. The multithreaded example uses the `MultiThreaded` package.

Open two terminals in the repository root. Start one server in the first, then run a client in the second. Stop the server with **Ctrl+C** before switching rows.

| Model | Terminal 1 · server | Terminal 2 · client |
| --- | --- | --- |
| Single thread | `java -cp out/single Server` | `java -cp out/single Client` |
| Thread per client | `java -cp out/multi MultiThreaded.Server` | `java -cp out/multi MultiThreaded.Client` |
| Fixed pool | `java -cp out/pool Server` | `java -cp out/pool Client` |

The single client prints this line once. Both concurrent clients start ten threads, so a successful run prints it ten times.

```text
Server: Server received: Hello from the client.
```

## Try ten clients against each server

Keep the workload constant by running `java -cp out/pool Client` against each server in turn. All clients connect to `localhost:8010` and speak the same protocol.

1. Start the single-threaded server. Watch each connection complete before the server handles the next one.
2. Switch to the thread-per-client server. Compare the order of connection messages and replies.
3. Switch to the fixed pool. Look for repeated worker names such as `pool-1-thread-1` in the server log. The same worker can handle several clients.

The pool limits active handlers to three. Its task queue is unbounded, so a sustained burst can still leave many accepted sockets waiting. The read timeout applies once a worker starts handling the socket. These examples demonstrate scheduling behavior and do not measure throughput.

## Troubleshooting

- **Address already in use** — Stop the previous server before starting another on port 8010.
- **Connection refused** — Wait for the listening message, then run the client again.
- **Could not find or load main class** — Run from the repository root and use the classpath and package name from the same row.

## Next experiments

Add a bounded work queue, compare response times under the same load, or extend the line protocol to parse an HTTP request and send a valid HTTP response.

## License

[MIT License](LICENSE) · Abhijai Jaiswal
