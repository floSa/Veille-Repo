# ruby/net-imap

> **Official IMAP client** in Ruby, to read, search and move emails programmatically.

## The problem
Speaking IMAP by hand means handling commands, complex responses and authentication.

## What it actually does
Sends commands, reads responses and turns them into typed structures.
Handles TLS, SASL mechanisms (including OAuth2) and protocol extensions.
Tested against a fake server.

## How it is wired
```mermaid
flowchart TD
  imap["imap.rb"] --> cfg["imap/config.rb"]
  imap --> rr["response_reader.rb"]
  rr --> rp["response_parser.rb"]
  rp --> rd["response_data.rb"]
  imap --> sasl["sasl.rb"]
  sasl --> auth["sasl/ scram plain"]
  tst["test fake_server"] --> imap
```

## Trying it
```bash
gem install net-imap
bin/setup
bin/test
```

## Cost and gotchas
Free, needs Ruby. The license is not identified by GitHub. An `expunge` without UIDPLUS can delete other flagged messages.

## What it is not
It is not a mail client nor SMTP sending.
It does not handle OAuth2 token renewal for you.

## Alternatives
No alternative named in the README.

## For you
Watch only if you have Ruby mail ingestion scripts; in Python, there are other routes.
