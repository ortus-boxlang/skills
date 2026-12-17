---
name: boxlang-sockets
description: "Use this skill when writing BoxLang or MatchBox code that opens sockets: socketNew() for unix, tcp and udp sockets, servers (bind, listen, accept), clients (connect), readLine/read/write/writeLine, UDP send/receive, event handlers (listen( fn ), onLine, onData, onDatagram, onOpen, onClose, onError), timeouts, closing from another thread, and TLS (verification, private CAs, serverName, client certificates, mutual TLS, startTls). Use it instead of Java NIO through createObject, so the code also runs on MatchBox."
---

# BoxLang Sockets

> BoxLang is the AI-native software productivity platform for building, modernizing and running applications, with developers and AI agents working together.

## Overview

`socketNew()` creates a fluent socket for **unix**, **tcp** and **udp**, with **TLS** for tcp. The same function with the same behavior exists on the BoxLang JVM and on MatchBox, so one script runs on both. Do not use `java.nio` through `createObject( "java", ... )` for sockets: it is JVM-only, has no timeouts on unix sockets, and needs a hand-built `SSLContext` for TLS.

Sockets need **BoxLang 1.21.0 or later**. Setup methods and writes **return the socket**, so calls chain.

## Create a socket

```boxlang
socketNew( type, [options] )
socketNew( { type: ..., ...options } )   // the struct holds the type and the options
```

| Option | Meaning |
|--------|---------|
| `type` | `unix`, `tcp` or `udp` |
| `tls` | `tcp` only: `true` or a struct (see TLS) |
| `charset` | Charset of text reads and writes. Default `UTF-8` |
| `timeout` | Default wait of a call in milliseconds. `0` waits for ever |

Passing a struct and an options argument together, an unknown option or `tls` on `udp` or `unix` throws `BoxSocketException`.

## Methods

| Method | Purpose |
|--------|---------|
| `bind( path )` / `bind( [host], port )` | Set the address. Port `0` picks a free port |
| `listen( [backlog] )` | Start a stream server |
| `connect( path )` / `connect( host, port )` | Connect a stream client |
| `accept( [timeoutMs] )` | Wait for a client, return its connected socket |
| `readLine( [timeoutMs] )` | Next line without its line ending. `null` at the end of the stream |
| `read( maxBytes, [timeoutMs] )` | Binary, up to `maxBytes`. `null` at the end of the stream |
| `write( data )` / `writeLine( text )` | String (in the charset) or binary. `writeLine` adds `\n` |
| `send( data, host, port )` / `receive( [maxBytes], [timeoutMs] )` | UDP. `receive` returns `{ data, address: { host, port } }` |
| `startTls( [options] )` | Upgrade a connected tcp socket to TLS |
| `timeout( ms )` / `mode( "0600" )` | Default wait / unix socket file permissions |
| `isOpen()`, `isConnected()`, `isListening()`, `isEncrypted()`, `type()`, `address()`, `remoteAddress()` | State. Addresses are `{ host, port }` or `{ path }` |
| `close()` | Close. Safe twice. Ends a call that waits on the socket in another thread |

## TCP server and client

```boxlang
listener = socketNew( "tcp" ).bind( "127.0.0.1", 8080 ).listen()

function serve( client ) {
    return asyncRun( () => {
        var line = client.readLine()
        while ( !isNull( line ) ) {          // null means the client hung up
            client.writeLine( "echo: " & line )
            line = client.readLine()
        }
        client.close()
    } )
}

while ( listener.isOpen() ) {
    try {
        serve( listener.accept() )
    } catch ( BoxSocketException e ) {
        break                                 // close() ends accept()
    }
}
```

```boxlang
client = socketNew( "tcp" ).connect( "127.0.0.1", 8080 )
println( client.writeLine( "ping" ).readLine( 5000 ) )
client.close()
```

## Unix sockets

```boxlang
server = socketNew( "unix" ).bind( "/run/user/1000/app/events.sock" ).mode( "0600" ).listen()
reply = socketNew( "unix" ).connect( path ).writeLine( "status" ).readLine()
```

Linux and macOS. The socket file must not exist when binding, and closing the listener removes it. `mode()` needs POSIX permissions, so it throws on Windows.

## UDP

```boxlang
receiver = socketNew( "udp" ).bind( "127.0.0.1", 9000 )
socketNew( "udp" ).send( "ping", "127.0.0.1", 9000 )
message = receiver.receive( 1024, 2000 )
receiver.send( "pong", message.address.host, message.address.port )
```

## Timeouts and closing

- A timeout argument beats the socket default. `0` means no limit.
- A wait that runs out throws `BoxSocketTimeoutException`. The socket **stays usable**.
- Every other failure (wrong state, refused connection, closed socket, TLS failure) throws `BoxSocketException`.
- `close()` from another thread or fiber ends a blocked `accept()`, `readLine()` or `read()`, which then throws `BoxSocketException`.

```boxlang
try {
    line = client.readLine( 2000 )
} catch ( BoxSocketTimeoutException e ) {
    println( "nothing arrived" )
}
```

## TLS

`tls: true` verifies the certificate chain **and the host name**.

| `tls` key | Meaning |
|-----------|---------|
| `verify` | `false` accepts any certificate. Default `true`. Tests only |
| `trust` | PEM file with extra certificate authorities. On a server with `clientAuth`, the only trusted client CAs |
| `clientCert`, `clientCertPassword` | PKCS12 identity (same names as `http()`), for a client or a server |
| `serverName` | Name that is checked and sent as SNI, instead of the host |
| `clientAuth` | `"required"` on a server asks for a client certificate (needs `trust`) |

```boxlang
// client with a private CA
client = socketNew( "tcp", { tls: { trust: "/certs/ca.pem" } } ).connect( "db.internal", 5433 )

// server with a PKCS12 identity, and mutual TLS
server = socketNew( { type: "tcp", tls: {
    clientCert: "/certs/server.p12", clientCertPassword: "secret",
    trust: "/certs/clients-ca.pem", clientAuth: "required"
} } ).bind( "0.0.0.0", 8443 ).listen()

// STARTTLS: plain first, then upgrade the same connection
mail = socketNew( "tcp" ).connect( "smtp.example.com", 587 )
mail.readLine()
mail.writeLine( "STARTTLS" )
mail.readLine()
mail.startTls( { trust: "/certs/ca.pem" } )
```

- A server needs `clientCert`. Without it `listen()` throws.
- A certificate for a name used with an IP address needs an IP entry, otherwise set `serverName`.
- `startTls()` throws if received bytes are unread. Read what the peer sent first.
- With TLS 1.3 a refused client certificate can show up on the first read, not on `connect()`.

## Handlers

Handlers let a socket call functions instead of waiting. They run on a thread (a fiber on MatchBox) of their own for each socket, one call at a time and in order.

```boxlang
listener = socketNew( "tcp" ).bind( "127.0.0.1", 8080 ).listen( ( client ) => {
    client.onLine( ( line, socket ) => socket.writeLine( "echo: " & line ) )
} )

device = socketNew( "tcp" ).connect( "10.0.0.7", 9100 )
device.onError( ( error, socket ) => println( error.message ) )
    .onClose( ( socket ) => println( "closed" ) )
    .onLine( ( line, socket ) => handle( line ) )   // attach the data handler last: it starts the loop
```

| Method | Called with |
|--------|-------------|
| `listen( fn )`, `onAccept( fn )` | The client, for each client |
| `onOpen( fn )` | The socket, once when the loop starts |
| `onLine( fn )`, `onData( fn )`, `onDatagram( fn )` | The line, bytes or `{ data, address }`, then the socket |
| `onError( fn )` | The error, then the socket |
| `onClose( fn )` | The socket, once when it closes |

- Lines, bytes and datagrams are exclusive: one data handler per socket.
- With handlers attached, `readLine()`, `read()`, `receive()` and `accept()` throw `BoxSocketException`. `write()` and `send()` still work.
- Return values are ignored. Reply with `write()` or `send()`.
- A handler error goes to `onError` and reading goes on. Without `onError`, the error is logged and the socket closes.
- Handlers of different sockets run at once: lock shared state. Everything is logged to `socket.log`.
- Bring results back to the main script with a future (`futureNew()` and `complete()`) or a shared struct.

## MatchBox

- The API and behavior are the same. A waiting call lets other fibers run, so only the calling fiber waits.
- Feature `bif-socket` (on by default). Not available in WebAssembly or ESP32 builds. Unix sockets are not available on Windows.

## Best Practices

- Pass a timeout to every call that waits, or set `timeout` on the socket.
- Close sockets in `finally`.
- Handle `BoxSocketTimeoutException` before `BoxSocketException`.
- Give each accepted client its own future or thread, and close the listener to stop the loop.
- Never use `verify: false` outside tests.

## Troubleshooting

- **`The TLS handshake failed`**: the CA is not trusted (add `trust`) or the certificate is not valid for the host (fix it or set `serverName`).
- **`A TLS server needs the tls option clientCert`**: add a PKCS12 identity.
- **`address in use`**: another socket listens on that port, or the unix socket file still exists.
- **A blocked call never returns**: it has no timeout and nothing closed the socket.
