# filegator/filegator

> **Self-hosted, multi-user web file manager** for teams sharing folders.

## The problem
Sharing and dropping files on a server without opening FTP or using a third-party cloud.
Each user must have their own rights and folder.

## What it actually does
Copy, move, edit, preview, zip and chunked upload with pause and resume.
Swappable storage through Flysystem: local, FTP, S3, Dropbox, Azure Blob.
Authentication by JSON file, database or WordPress, with roles.
Vue interface and PHP API, with no mandatory database.

## How it is wired
```mermaid
flowchart TD
  views["frontend/views/"] --> api["frontend/api/api.js"]
  api --> idx["index.php"]
  idx --> app["backend/App.php"]
  app --> rt["routes.php"]
  rt --> ctl["FileController"]
  ctl --> auth["Auth/Adapters"]
  ctl --> sto["Storage/Filesystem.php"]
```

## Trying it
```bash
docker run --rm -p 8080:8080 filegator/filegator:v7
# http://127.0.0.1:8080, identifiants admin/admin123
```

## Cost and gotchas
Free (MIT). Change the default password before any exposure.
Version 8 is announced; the hosting links in the README may be affiliate links.

## What it is not
Not a synchronisation tool.
No symbolic links and no owner changes, and very full folders slow it down.

## Alternatives
No alternative named in the README.

## For you
Watch it: handy for giving non-technical people access to a data drop S3 bucket without writing an interface.
