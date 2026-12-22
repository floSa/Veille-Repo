# remy/mit-license

> Service that hosts a personal MIT license page per subdomain.

## The problem
Copying the MIT text and keeping the year up to date in every project is repetitive.
A stable link avoids that maintenance.

## What it actually does
A JSON file in users/ (at minimum `copyright`) creates your subdomain on mit-license.org.
The page renders as HTML or text, with a choice of CSS theme and optional gravatar.
The URL lets you fix the years and choose MIT or ISC.

## How it is wired
```mermaid
flowchart TD
  SRV["server.js"] --> GET["routes/get.js"]
  SRV --> POST["routes/post.js"]
  GET --> LOAD["lib/load-user.js"]
  LOAD --> USERS["users/*.json"]
  POST --> USERS
  GET --> MIT["licenses/MIT.ejs"]
```

## Trying it
No command documented: you create a `nom.json` file in users/ and open a pull request.
```bash
# contenu du fichier : {"copyright": "Nom, https://exemple.com"}
```

## Cost and gotchas
Free, hosted on Heroku and funded by donations.
The name and, if you include it, the email become public.

## What it is not
Not a license compliance or audit tool.
The link does not replace the LICENSE file expected in a repository.

## Alternatives
None named in the README.

## For you
Skip it for data or MLOps work: a LICENSE file in the repository does the job without depending on a third-party service.
