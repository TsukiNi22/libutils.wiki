> [!NOTE]
> Section `_Socket` (from `_Network`) · Namespace `utils::network` · Headers `utils/network/socket/`

The socket layer used by the [Network](Network) `Server` and `Client`: it opens the connection, splits the stream into payloads and buffers what is not complete yet. One socket object handles every fd of a server (each method takes the fd, `-1` = the socket itself).

> [!NOTE]
> Same API on Unix and Windows (Winsock 2 through [Platform](Platform)). The old `utils::network::socket` names were removed in `v4.0.0`: use `utils::network`.

## Table of Contents
 - [Classes](#classes)
 - [Connection](#connection)
 - [Payloads](#payloads)
 - [Settings](#settings)
 - [Tools](#tools)
 - [Custom socket](#custom-socket)

## Classes

| Class | Description |
| ----- | ----------- |
| `ISocket` | Interface used by the `Server` / `Client` |
| `ASocket` | Common implementation: buffers, payload splitting, overflow check |
| `TCPSocket` | TCP implementation (`connect`, `listen`, `accept`, `recv`, `send` of [Platform](Platform), `MSG_NOSIGNAL`) |

## Connection

| Method | Description |
| ------ | ----------- |
| `connect(address)` | Connect as a client |
| `listen(address)` | Listen as a server |
| `accept()` | Accept a new client, return its fd (server only) |
| `close()` | Close the socket, `connect` / `listen` can be used again |
| `reset()` | Forget the fd and the buffers **without closing** the fd |
| `getFd()` | fd of the socket (`-1` = closed) |

## Payloads

| Method | Description |
| ------ | ----------- |
| `send(s, fd = -1)` | Send `s` followed by the separator now |
| `sendBuffered(s, fd = -1)` / `flush(fd = -1)` | Store the payload, send the stored ones |
| `receive(fd = -1)` | Read **once** (after a poll event) into the internal buffer, never waits for a full payload, returns the number of bytes read |
| `recv(fd = -1)` | Read until one full payload is available and return it (the rest stays in the buffer) |
| `recvAll(fd = -1)` | Return every full payload of the buffer |
| `empty(fd = -1)` | No full payload in the buffer |
| `discard(fd = -1)` | Forget the buffers of a fd (closed client), `-1` = every fd |

## Settings

| Method | Default | Description |
| ------ | ------- | ----------- |
| `setPayloadSeparator(char)` / `setPayloadSeparator(std::string)` | `'\n'` | End of a payload (an empty separator = raw mode, every read is a payload) |
| `setChunckSize(size)` | `4096` | Bytes read per call |
| `setOverflow(size)` | `4048` | Characters without a separator before a `Socket` error (`0` = unlimited) |

## Tools

| Function | Description |
| -------- | ----------- |
| `is_ip(s)` | Is `s` an IPv4 address |
| `resolve_hostname(hostname)` | IPv4 of a hostname |
| `resolve_address(address)` | Fill the ip of the `Address` from its hostname (done by the `Client` constructor) |

## Custom socket
`TCPSocket` is `final` on its methods: a new transport derives `ASocket`, implements `connect` / `listen` and the 3 system calls, and returns `true` from the matching `has*Overload()` so that `ASocket` uses them (the buffering and payload splitting stay the ones of `ASocket`).

```cpp
#define _Socket
#include <utils/utils.hpp>

class MySocket: public utils::network::ASocket {
    public:
        void connect(const utils::network::Address& address) override; // set the fd of the socket
        void listen(const utils::network::Address& address) override;

        bool hasAcceptOverload(void) const override {return true;};
        bool hasRecvOverload(void) const override   {return true;};
        bool hasSendOverload(void) const override   {return true;};
        int accept(int fd, sockaddr* addr, socklen_t* len) const override;
        ssize_t recv(int fd, char* buf, std::size_t len) const override;
        ssize_t send(int fd, const char* buf, std::size_t len) const override;
};

utils::network::Server server(std::make_shared<MySocket>(), {{"", ""}, 4242});
```
