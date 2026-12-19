# razeencheng/iosbackup

> iPhone and iPad backup to your Linux NAS, driven from a browser.

## The problem
Backing up an iPhone without iCloud or a powered-on computer means plugging in the cable every time.

## What it actually does
A single-administrator Go server launches backups through libimobiledevice, usbmuxd and netmuxd in a privileged container. USB detection, scheduled and Wi-Fi backups, read-only inspection, optional notifications (Telegram, SMTP, webhook...). A connector lets you plug the device into another machine.

## How it is wired
```mermaid
flowchart TD
  A["cmd/iosbackup/main.go"] --> B["internal/app/http_server.go"]
  B --> C["internal/app/backup.go et scheduler.go"]
  C --> D["internal/app/muxd.go"]
  C --> E["internal/backupstore/"]
  C --> F["internal/app/notification.go"]
  G["cmd/iosbk-connector/main.go"] --> H["internal/connector/"]
```

## Trying it
```bash
mkdir -p "$HOME/iosbackup-deploy" && cd "$HOME/iosbackup-deploy"
curl -fL https://raw.githubusercontent.com/razeencheng/iosbackup/main/compose.yaml -o compose.yaml
docker compose up -d
docker compose logs iosbackup
```

## Cost and gotchas
Free. The container requires `--privileged`, `--network host` and USB access: host-equivalent access, never to be exposed on the Internet. You need enough disk for a full backup and must keep `data/configs` (master key).

## What it is not
Not a multi-user service. Full restore, unpacking and local deletion are experimental and disabled by default. Windows and macOS are not natively supported.

## Alternatives
No alternative named in the README.

## For you
Ignore: personal phone backup unrelated to data or MLOps, and run in a privileged container.
