# orbeon/orbeon-forms

> **Builder and engine for complex web forms for organisations, self-hosted or in the cloud.**

## The problem
Managing many regulated forms with custom code is expensive to maintain.
One-off survey tools cover neither access control, versioning nor PDF.

## What it actually does
Form Builder creates forms in the browser; Form Runner executes them with validation, attachments and multiple pages.
The XForms engine in Scala compiles and runs the definitions, with a JavaScript client.
It produces PDF and Excel and integrates through HTTP services, databases and Java or JavaScript APIs.

## How it is wired
```mermaid
flowchart TD
  XA["xforms-analysis"] --> XC["xforms-compiler"]
  XC --> XR["xforms-runtime"]
  XR --> XW["xforms-web - client JS"]
  XR --> FR["form-runner"]
  FR --> FB["form-builder"]
  FR --> WAR["orbeon-war"]
  DOCK["docker/ - images Tomcat"] --> WAR
```

## Trying it
No command documented in the README: online demo, Docker image of the PE edition with a trial licence, or deployment in a servlet container such as Tomcat.

## Cost and gotchas
The community edition is free but self-supported; the professional version is paid.
You have to operate a Java servlet container and a database.

## What it is not
Not a lightweight survey tool, and not entirely free: advanced features are reserved for the PE edition.
The demo is public: do not enter any private data.

## Alternatives
None named in the README.

## For you
Skip with an AI profile: Java form collection only helps if a business project requires it.
