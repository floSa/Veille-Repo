# socketio/socket.io-client-swift

> **Socket.IO client** in Swift for iOS and macOS applications.

## The problem
Talking in real time to a Socket.IO server requires handling protocol, reconnection and acknowledgements.

## What it actually does
Connects to Socket.IO 2.0 to 4.x servers, over polling or WebSocket, with TLS and binary.
`SocketManager` creates the named sockets and shares the transport engine.
Events and acknowledgements with a timeout.

## How it is wired
```mermaid
flowchart TD
  mgr["SocketManager.swift"] --> cli["SocketIOClient.swift"]
  mgr --> eng["SocketEngine.swift"]
  eng --> poll["SocketEnginePollable.swift"]
  eng --> ws["SocketEngineWebsocket.swift"]
  eng --> parse["SocketParsable.swift"]
  cli --> ack["SocketAckManager.swift"]
```

## Trying it
```bash
carthage update --platform ios,macosx
pod install
```

## Cost and gotchas
Swift 4 or 5 and Xcode. No push since October 2024; check compatibility with your Xcode.

## What it is not
It is neither a server nor a generic WebSocket client.

## Alternatives
None named in the README.

## For you
Skip: a client building block for Apple applications, outside the data scope.
