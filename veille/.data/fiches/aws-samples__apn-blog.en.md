# aws-samples/apn-blog

> **Sample code** from the AWS Partner Network blog posts, one folder per post.

## The problem
A technical article without code forces you to retype everything.
The repository gathers the associated configurations.

## What it actually does
Contains standalone examples: CloudEndure migration, Terraform infrastructure, API authorization by Lambda, containers.
Each folder has its entry point: `main.tf`, CloudFormation template or playbooks.

## How it is wired
```mermaid
flowchart TD
  ces["CloudEndure.py"] --> ce["playbooks Ansible"]
  tm["terraform_demo/main.tf"] --> asg["autoscaling_groups"]
  tm --> elb["load_balancers"]
  spa["SinglePageApp"] --> cf["CloudformationTemplate"]
  cf --> lam["CustomAuth.js"]
```

## Trying it
No command documented.

## Cost and gotchas
An AWS account is required and the deployed resources are billed.
Archived repository, not updated since 2022.

## What it is not
Not a library or a production-ready template.
The README fits in one line: the exact content of each example is not described there.

## Alternatives
None cited in the README.

## For you
Skip: archived and dated examples, services such as CloudEndure should be checked before any reuse.
