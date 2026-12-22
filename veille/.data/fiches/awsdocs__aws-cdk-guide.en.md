# awsdocs/aws-cdk-guide

> **Sources of the AWS CDK developer guide**, to report and fix the documentation.

## The problem
The documentation of an infrastructure tool ages quickly and readers want to be able to fix it.

## What it actually does
Contains the sources of the CDK v2 guide; `book.adoc` assembles the chapters, from concepts to the CLI reference.
`build.xml` is used to generate the published output.
Pull requests target the `main` branch.
The README mentions Markdown files, the architecture based on the code speaks of AsciiDoc.

## How it is wired
```mermaid
flowchart TD
  BD["build.xml"] --> BK["book.adoc"]
  BK --> HM["home.adoc"]
  HM --> GS["getting-started.adoc"]
  GS --> CO["constructs.adoc"]
  CO --> ST["stacks.adoc"]
  BK --> RC["ref-cli-cmd.adoc"]
```

## Trying it
The README commands are internal to Amazon (`brazil-build server`) and unusable outside.

## Cost and gotchas
Free to read. The build depends on internal tools and fails on Mac.
Feedback sent through the button on the published pages goes to an internal tracker.

## What it is not
Not the CDK itself or the API reference, which have their own repositories.
Not an executable tutorial.

## Alternatives
- AWS CDK repository: for API reference issues.
- CDK Workshop repository: to learn by practice.

## For you
Watch: worth consulting if you deploy ML pipelines on AWS as infrastructure as code, otherwise useless.
