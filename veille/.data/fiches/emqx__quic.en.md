# emqx/quic

> **Erlang and Elixir binding to msquic, to use the QUIC protocol.**

## The problem
The BEAM does not provide QUIC transport for Erlang services.

## What it actually does
A C NIF calls msquic; Erlang processes receive the connection and stream messages.
Lets you listen, connect, open streams and exchange data.
TLS via embedded quictls or system OpenSSL.
Hot upgrade limited to patch versions.

## How it is wired
```mermaid
flowchart TD
  qe["src/quicer.erl"] --> qc["quicer_connection.erl"]
  qc --> qs["quicer_stream.erl"]
  qe --> qn["quicer_nif.erl"]
  qn --> nif["c_src/quicer_nif.c"]
  gs["get-msquic.sh"] --> cm["CMakeLists.txt"]
  cm --> nif
```

## Trying it
```bash
make ci
QUICER_TLS_VER=auto make
make doc
```

## Cost and gotchas
Real requirements: OTP 25 or later, rebar3 and CMake 3.16.
"Preview" status; an error in a NIF can bring down the virtual machine.

## What it is not
Not an HTTP/3 stack or a broker.
Not usable outside the Erlang ecosystem.

## Alternatives
No alternative repository named in the README.

## For you
Skip it unless you do Erlang: your data and Python stack gets nothing from it.
