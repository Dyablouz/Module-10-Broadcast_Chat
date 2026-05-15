# Reflection

## How to Run

Open one terminal for the server:

cargo run --bin server

The server will listen on `127.0.0.1:2000`

After that, open other terminals for clients:

cargo run --bin client

Each client connects to the server using a websocket.

## What Happens When a Client Sends Text

When text is typed in a client terminal and Enter is pressed, the client sends that line to
the server through the websocket connection.

The server receives the message, prints it in the server terminal, and sends it into a
Tokio broadcast channel. Every connected client has subscribed to that broadcast channel,
so the message is forwarded back to all connected clients.

Example :

![Server Result](images/Server.png)

![Client1 Result](images/Client1.png)

![Client2 Result](images/Client2.png)

![Client3 Result](images/Client3.png)

This happens because the program uses "tokio::select!" in both the server and client. The
server can wait for new messages from a client and broadcast messages to that client at
the same time. The client can also wait for keyboard input and incoming websocket
messages at the same time.

## Modifying Port

The websocket port was changed from "2000" to "8080".

There are two sides that must use the same port:

1. The server side is defined in "src/bin/server.rs":

TcpListener::bind("127.0.0.1:8080")
On line 43

2. The client side is defined in "src/bin/client.rs":

ClientBuilder::from_uri(Uri::from_static("ws://127.0.0.1:8080"))
On line 13

The websocket protocol is defined in the client URI with the "ws://" prefix. The server
does not write "ws://" directly because it first accepts a normal TCP connection with
"TcpListener", then upgrades that connection into a websocket using:

ServerBuilder::new().accept(socket).await

The application still uses the same websocket protocol. Only the port number changed.
If the server and client use different ports, the client cannot connect because it will be
looking for the websocket server in the wrong place.
