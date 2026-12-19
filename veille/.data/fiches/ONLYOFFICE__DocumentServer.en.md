# ONLYOFFICE/DocumentServer

> Self-hosted collaborative office suite (text, spreadsheet, presentation, PDF), to be integrated into a platform.

## The problem
Edit Office documents with several people, inside your own application, without sending the files to a third party.

## What it actually does
Provides web editors for documents, spreadsheets, presentations, forms and PDF, compatible with OOXML, with collaborative editing. A server orchestrates the sessions, a conversion engine handles the formats, and connectors link more than 50 platforms. Version 10.0 adds AI tools, installed separately in the free version.

## How it is wired
```mermaid
flowchart TD
  A["Application hôte"] --> B["server"]
  B --> C["web-apps"]
  C --> D["sdkjs"]
  D --> B
  B --> E["core (conversion)"]
  E --> F["core-fonts / document-formats"]
```

## Trying it
```bash
sudo docker run -i -t -d -p 80:80 -e JWT_SECRET=my_jwt_secret onlyoffice/documentserver
```

## Cost and gotchas
The Community edition is free (AGPL v3) but recommended for up to 20 users. Admin Panel, AI tools, clustering and mobile web are reserved for the Enterprise and Developer editions, which are paid. Since 10.0, JWT is enabled by default.

## What it is not
Not a simple editor: it is a server to be connected to an application. No file or account management in the Community version.

## Alternatives
No alternative named in the README (Nextcloud, ownCloud, Moodle are cited there as integrated platforms).

## For you
Keep an eye on it: useful for editing documents in an internal tool without a third-party cloud, but far from the data/AI core; the AGPL license needs attention.
