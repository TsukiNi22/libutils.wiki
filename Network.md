> [!NOTE]
> Section `_Network` (group `_Handling`) · Namespace `utils::network` · Headers `utils/network/`

A TCP `Server` and `Client` built on a socket ([Socket](Socket)). The messages (**payloads**) are strings separated by `'\n'` by default; `listen` reads what is available without blocking, `join` waits for the next event. Same API on Unix and Windows (the epoll is emulated over `WSAPoll` on Windows, see [Platform](Platform#windows-behavior)).

## Table of Contents
 - [Types](#types)
 - [Server](#server)
 - [Client](#client)
 - [Threads](#threads)
 - [Example](#example)
 - [C API](#c-api)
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

## C API
| C++ | C |
|---|---|
| `std::make_shared<TCPSocket>()` | `utils_socket_create_tcp()`; a transport of the C side: `utils_socket_create(&callbacks, data)` (`utils_socket_callbacks_t`) |
| `Server(socket, address)` / `Client(socket, address)` | `utils_server_create(socket, &address)` / `utils_client_create(socket, &address)` (socket `NULL` = a new TCP socket, address `NULL` = the default one) |
| `Address` | `utils_network_address_t` |
| `server.listen()` | `utils_server_listen(server, messages)` into a `utils_network_messages_t*` (fd → payloads) |
| `client.listen()` | `utils_client_listen(client, payloads)` into a `utils_payloads_t*` |
| `send(payload)` / `send<true>` / `flush` | `utils_*_send(..., data, size)` / `utils_*_send_buffered` / `utils_*_flush` (a payload can hold `'\0'`) |
| `getStatus()` | `utils_*_get_status` (`C_API_NETWORK_STATUS_*`) |
| `is_ip` / `resolve_hostname` | `utils_network_is_ip` / `utils_network_resolve_hostname` (and `_r`) |

```c
#define _POSIX_C_SOURCE 200809L // strict C on Unix: the POSIX structures (pid_t, struct sockaddr...)
#define _Network
#include <utils.h>
#include <stdio.h>
#include <string.h>

int main(void)
{
    utils_client_t* client = utils_client_create(NULL, NULL);     // new TCP socket, localhost:8080
    utils_payloads_t* payloads = utils_payloads_create();
    int ret = 1;

    if (client && payloads && utils_client_start(client) == UTILS_OK
        && utils_client_send(client, "hello", strlen("hello")) == UTILS_OK
        && utils_client_join(client) == UTILS_OK
        && utils_client_listen(client, payloads) == UTILS_OK) {
        for (size_t i = 0; i < utils_payloads_count(payloads); ++i)
            printf("%s\n", utils_payloads_get(payloads, i, NULL));
        ret = 0;
    } else {
        fprintf(stderr, "%s\n", utils_exception_format());
    }
    utils_payloads_destroy(payloads);
    utils_client_destroy(client);
    return ret;
}
```

Every function of the C API of the section, read from its header: [C API](https://tsukini22.github.io/libutils/docs/network.html#c-api).

## Errors

| Code | When |
| ---- | ---- |
| `AlreadyRunning`, `Killed` (warnings) | `start` while up / after a `kill` |
| `UnknownFd` | `listen(fd)` / `send(fd)` / `join(fd)` on an unknown client |
| `SocketInit`, `Socket`, `Poll`, `Accept` | Socket / epoll failure (the server is `Crashed`); `Socket` also for a payload over the overflow limit |
| `SocketClosed` (`None`) | The peer closed the connection (the status becomes `Down`) |
