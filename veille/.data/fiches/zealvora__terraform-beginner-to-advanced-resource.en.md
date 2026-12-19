# zealvora/terraform-beginner-to-advanced-resource

> Terraform example files accompanying a Terraform Associate certification prep course.

## The problem
Following a Terraform course without the video's files means retyping everything.

## What it actually does
Seven sections of Markdown notes and `.tf` examples: first EC2, variables, provisioners, modules and workspaces, remote state, security (Vault), Terraform Cloud. The README is very short: it points to the course's Discord community.

## How it is wired
```mermaid
flowchart TD
  A["Readme.md"] --> B["Section 1 first-ec2.md"]
  B --> C["Section 2 variables.tf"]
  C --> D["Section 3 local-exec.tf"]
  D --> E["Section 4 modules/ec2/ec2.tf"]
  E --> F["Section 5 remote-backend/backend.tf"]
  F --> G["Section 6 vault.tf"]
  G --> H["Section 7 terraform-cloud.md"]
```

## Trying it
No command documented in the README. The repository is meant to be used with the course video.

## Cost and gotchas
The repository is free; the video course is external, and deploying the examples creates cloud resources (EC2) at your expense, with no command given.

## What it is not
Not standalone documentation nor a reusable module: without the video, there is little explanation. No license.

## Alternatives
No alternative named in the README.

## For you
Ignore: useful only if you follow this specific course; for ML infrastructure, the official Terraform documentation does better.
