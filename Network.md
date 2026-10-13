> [!NOTE]
> Section `_Network` (group `_Handling`) · Namespace `utils::network` · Headers `utils/network/`

A TCP `Server` and `Client` built on a socket ([Socket](Socket)). The messages (**payloads**) are strings separated by `'\n'` by default; `listen` reads what is available without blocking, `join` waits for the next event. Same API on Unix and Windows (the epoll is emulated over `WSAPoll` on Windows, see [Platform](Platform#windows-behavior)).

## Table of Contents
 - [Types](#types)
 - [Server](#server)
 - [Client](#client)
 - [Threads](#threads)
 - [Example](#example)
 - [Errors](#errors)

## Types

| Type | Definition |
| ---- | ---------- |
| `Payload` | `std::string` (one message, without its separator) |
| `Payloads` | `std::vector<Payload>` |
| `Ip` | `std::pair<std::string, std::string>`: `<ipv4 or hostname, hostname>` |
| `Address` | `{Ip ip = {"localhost", ""}, std::uint16_t port = 8080}` (the ip is ignored by a server, port `0` = any free port) |
| `Status` | `Up`, `Down` (stopped, can be restarted), `Terminated` (killed), `Crashed` |

| Define | Value |
| ------ | ----- |
| `DEFAULT_IP` / `DEFAULT_PORT` | `"localhost"` / `8080` |
| `OVERFLOW_LIMIT` | `4048` characters without a separator before an error |
| `SOCKET_CHUNK_SIZE` | `4096` bytes read per call |
| `SOCKET_TIMEOUT` | `7` seconds |

## Server
`Server(std::shared_ptr<ISocket> socket, Address address = {})`, every client is identified by its fd.

| Method | Description |
| ------ | ----------- |
| `start()` | Listen on the address (restart after a `stop`) |
| `stop()` / `kill()` | Close every connection; after `kill` the server can't be restarted |
| `listen()` | Accept the new clients, read what is available, return `fd -> Payloads` (cleared at the next call) |
| `listen(fd)` | Same for one client (`UnknownFd` if not connected) |
| `join(fd = -1)` | Wait for the next event (any client, or one fd) |
| `send<buffered = false>(fd, payload)` | Send now, or store it until `flush` |
| `flush()` / `flush(fd)` | Send the stored payloads |
| `getFds()` | Connected clients |
| `getStatus()` | `Status` |

## Client
`Client(std::shared_ptr<ISocket> socket, Address address = {})`, the hostname of the address is resolved by the constructor.

| Method | Description |
| ------ | ----------- |
| `start()` / `stop()` / `kill()` | Connect / disconnect / disconnect for good |
| `listen()` | Read what is available, return the `Payloads` (cleared at the next call) |
| `join()` | Wait for the next event |
| `send<buffered = false>(payload)` / `flush()` | Send now or later |
| `getStatus()` | `Status` (`Down` when the server closed the connection) |

## Threads
`stop()` and `kill()` can be called from another thread while a `listen` / `join` runs: the `join` returns, the epoll is closed when the last `join` leaves. Sending to a closed peer never raises `SIGPIPE`.

## Example
```cpp
#define _Network
#include <utils/utils.hpp>

// Server: echo every payload
utils::network::Server server(std::make_shared<utils::network::TCPSocket>(), {{"", ""}, 4242});
server.start();
while (server.getStatus() == utils::network::Status::Up) {
    server.join();
    for (const auto& [fd, payloads]: server.listen())
        for (const utils::network::Payload& payload: payloads)
            server.send(fd, payload);
}

// Client
utils::network::Client client(std::make_shared<utils::network::TCPSocket>(), {{"127.0.0.1", ""}, 4242});
client.start();
client.send("hello");
client.join();
for (const utils::network::Payload& payload: client.listen())
    std::cout << payload << std::endl;
```

## Errors

| Code | When |
| ---- | ---- |
| `AlreadyRunning`, `Killed` (warnings) | `start` while up / after a `kill` |
| `UnknownFd` | `listen(fd)` / `send(fd)` / `join(fd)` on an unknown client |
| `SocketInit`, `Socket`, `Poll`, `Accept` | Socket / epoll failure (the server is `Crashed`); `Socket` also for a payload over the overflow limit |
| `SocketClosed` (`None`) | The peer closed the connection (the status becomes `Down`) |
