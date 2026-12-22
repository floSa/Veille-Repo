# fullstorydev/grpcurl

> **A curl for gRPC servers**, which sends JSON from the command line or scripts.

## The problem
gRPC encodes in binary protobuf over HTTP/2: `curl` cannot test a service.
You would have to write a client for every trial.

## What it actually does
It invokes methods, including bidirectional streaming, from JSON messages.
It lists and describes services and types through server reflection, `.proto` files or protosets.
TLS, mutual TLS and plaintext are supported; `-H` adds metadata.
The repository also exposes a Go package for building other dynamic invocation tools.

## How it is wired
```mermaid
flowchart TD
  CM["cmd/grpcurl/grpcurl.go"] --> GC["grpcurl.go"]
  GC --> DS["desc_source.go"]
  GC --> IV["invoke.go"]
  DS --> IV
  IV --> FM["format.go"]
  TS["internal/testing/test_server.go"] --> GC
```

## Trying it
```bash
brew install grpcurl
go install github.com/fullstorydev/grpcurl/cmd/grpcurl@latest
grpcurl -plaintext grpc.server.com:80 my.custom.server.Service/Method
grpcurl localhost:8787 list my.custom.server.Service
```

## Cost and gotchas
Free, binary or Docker image. Without reflection on the server, you have to supply the `.proto` files or protoset.
Under Docker, `localhost` requires `host.docker.internal` or the host network, and `-d @` requires `-i`.

## What it is not
Not a load tool nor a graphical interface.
Arguments must come before the address and the method name.

## Alternatives
No alternative named in the README.

## For you
Adopt it for debugging model servers or services exposed over gRPC, without writing a throwaway client.
