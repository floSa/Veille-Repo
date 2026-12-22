# languagetool-org/languagetool

> Multilingual **grammar checker** to self-host or call through an HTTP API.

## The problem
A simple spell checker lets grammar and agreement mistakes through.
Sending your texts to a third-party service raises a confidentiality problem.

## What it actually does
The `languagetool-core` engine analyzes text with the rules of each language module, for more than twenty languages including French.
It is used as an HTTP server, standalone app, command line or Java library.
A public server also exists, as do community-maintained Docker images.

## How it is wired
```mermaid
flowchart TD
  POM["pom.xml racine Maven"] --> CORE["languagetool-core"]
  CORE --> LANG["languagetool-language-modules"]
  LANG --> SRV["languagetool-server"]
  LANG --> STA["languagetool-standalone"]
  LANG --> CMD["languagetool-commandline"]
  SRV --> HTTP["languagetool-http-client"]
```

## Trying it
```bash
git clone --depth 5 https://github.com/languagetool-org/languagetool.git
mvn clean test
./build.sh languagetool-standalone package -DskipTests
```

## Cost and gotchas
Java 17 and Maven to build; more than 1,500 MB of disk for a full clone. The core is free (LGPL 2.1 or later).

## What it is not
The Docker images cited are community ones, not official.
This repository is the free core; the README does not describe the paid offers.

## Alternatives
None named in the README.

## For you
Adopt it as a local server to proofread texts or clean corpora without sending data outside.
