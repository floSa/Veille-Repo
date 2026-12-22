# basecamp/bc-integrations

> **Directory** of third-party Basecamp integrations, fed by vendors via pull request.

## The problem
A vendor who integrates with the Basecamp API wants to be visible to users.
A simple and controlled process is needed to sign up.

## What it actually does
You add a 256x256 PNG icon and an entry in `integrations.yml`.
Each entry carries a title, a 160-character description, an https URL, an image and a category.
A check runs on the pull request and lists what needs fixing.
The validated list feeds basecamp.com/extras.

## How it is wired
```mermaid
flowchart TD
A["Pull request"] --> C["integrations.yml"]
A --> D["icons/"]
A --> E["bin/ci"]
E --> F["vérification des champs"]
C --> F
C --> H["basecamp.com/extras"]
```

## Trying it
No command documented: you open a pull request.

## Cost and gotchas
The URL must point to your product's site or help, never to a code repository.
No license declared.

## What it is not
Not an integration library or the API documentation.
No open source repository accepted as a target.

## Alternatives
None named in the README.

## For you
Skip, unless you publish a product plugged into Basecamp, since there is nothing to run.
