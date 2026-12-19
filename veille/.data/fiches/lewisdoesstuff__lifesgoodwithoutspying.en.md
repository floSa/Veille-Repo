# lewisdoesstuff/lifesgoodwithoutspying

> Homebrew app for rooted LG TVs that cuts ads, ACR and voice capture.

## The problem
LG webOS TVs send advertising and content-recognition data, and keep voice services running.

## What it actually does
Generates an `/etc/hosts` that blocks LG domains, stops the ad, ACR, telemetry and voice services, then mounts inert replacements over them. Wipes buffered ACR and voice files. An optional DNS filter and reapplication at boot via the Homebrew Channel complete the set.

## How it is wired
```mermaid
flowchart TD
    A["App Homebrew Channel"] --> B["nospy-ctl.sh"]
    B --> C["/etc/hosts généré"]
    B --> D["Services arrêtés et remplacés par des stubs"]
    B --> E["Filtre DNS : option"]
    B --> F["Hook init.d au démarrage"]
```
Simplified diagram based on the sheet, no diagram provided.

## Trying it
```sh
./build.sh
ares-install <périphérique> dist/*.ipk
rm -rf /var/lib/webosbrew/lifesgoodwithoutspying*
```

## Cost and gotchas
Free, but you need a rooted LG TV with the Homebrew Channel (webOS 4 or later). The code is largely AI-generated, by the author's own admission. Uninstalling without disabling first leaves traces.

## What it is not
Not a tool for a non-rooted TV. Blocking the SDP service may prevent the LG Content Store from opening. Encrypted DNS services can bypass the blocking.

## Alternatives
LG App Update Blocker, cited as a tool that writes to `/etc/hosts`.

## For you
Ignore: useful for your privacy on a rooted TV, but unrelated to data, AI or MLOps work.
