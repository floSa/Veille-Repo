# Flowseal/tg-ws-proxy

> **Local MTProto proxy** that routes Telegram Desktop through WebSocket.

## The problem
Telegram Desktop is slow or loads media poorly on some networks.

## What it actually does
Listens on `127.0.0.1:1443`, identifies the targeted data centre and relays the encrypted traffic over TLS WebSocket.
If the WebSocket fails, it falls back to a Cloudflare proxy or a direct TCP connection.
A system tray application handles settings, logs and updates.

## How it is wired
```mermaid
flowchart TD
  tg["Telegram Desktop"] --> proxy["proxy/tg_ws_proxy.py"]
  tray["utils/tray_common.py"] --> proxy
  proxy --> ws["proxy/raw_websocket.py"]
  ws --> dc["Telegram DC"]
  proxy --> cf["proxy/cf_h2.py"]
  proxy --> conf["proxy/config.py"]
```

## Trying it
No command in the README: download the executable from the releases page, then choose « Открыть в Telegram » in the system tray menu.

## Cost and gotchas
Free. README in Russian. Antivirus software flags the executable because of its packaging, and the README advises disabling it: be careful.
On Linux, AppIndicator is required.

## What it is not
Not a VPN: only Telegram is affected.
Not a shared proxy or a hosted service; it runs on your machine.

## Alternatives
None cited in the README.

## For you
Skip: a Telegram-specific networking tool, unrelated to data or AI, and whose binary calls for caution.
