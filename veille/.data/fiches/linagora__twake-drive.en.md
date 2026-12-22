# linagora/twake-drive

> Free web file **manager** on cozy-stack, an alternative to Google Drive.

## The problem
Storing and sharing your files with a proprietary service takes away control over your data.

## What it actually does
Folder tree, file and folder upload, sharing by URL and between instances, search.
React application whose business logic lives in `src/modules`, built with rsbuild.
Tested with jest and Playwright scenarios.

## How it is wired
```mermaid
flowchart TD
  LIB["src/lib"] --> MOD["src/modules"]
  MOD --> CMP["src/components"]
  HK["src/hooks"] --> CMP
  RS["rsbuild.config.mjs"] --> MOD
  PLG["plugins/onlyoffice-scribe"] --> RS
  E2E["e2e/tests"] --> CMP
```

## Trying it
```sh
git clone https://github.com/linagora/twake-drive.git
cd twake-drive
yarn install
yarn watch
docker run --rm -it -p 8080:8080 -v "$(pwd)/build/drive":/data/cozy-app/drive cozy/cozy-app-dev
```

## Cost and gotchas
Free, but the application requires cozy-stack and the Node version in `.nvmrc`. AGPL-3.0 applies to networked services.

## What it is not
Not a standalone storage server: it is the interface.
The README describes development, not production operation.

## Alternatives
Not documented in the README.

## For you
Worth watching if you want to host sovereign documents for a corpus, but the dependency on cozy-stack makes trying it heavier.
