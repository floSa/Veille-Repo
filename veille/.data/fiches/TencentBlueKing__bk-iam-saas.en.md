# TencentBlueKing/bk-iam-saas

> **SaaS interface of the BlueKing permission centre**, for administrators of that platform.

## The problem
Managing the rights of many business systems by hand leads to inconsistent permissions.
Granting them at the level of each instance requires a central model.

## What it actually does
Offers ABAC access control with instance-level permissions.
Rights are obtained by request, by joining a user group or by assignment from an administrator.
Three levels of administration, and rights management by organisation. Relies on the bk-iam backend.

## How it is wired
```mermaid
flowchart TD
  SRC["frontend/src Vue"] --> BE["saas/backend"]
  CONF["saas/config celery_app.py"] --> BE
  BIN["saas/bin start.sh"] --> CONF
  DOCKER["Dockerfile et build.sh"] --> BIN
  RES["saas/resources app.yml"] --> BE
```

## Trying it
No command documented in the README, which points to a local development guide.

## Cost and gotchas
Requires the bk-iam backend and is part of the BlueKing ecosystem. Documentation mainly in Chinese, English available.

## What it is not
It is not a ready-to-use generic identity provider.
It is not the authorisation engine alone, which is in bk-iam.

## Alternatives
- TencentBlueKing/bk-iam: the permission backend, without this interface.

## For you
Skip outside BlueKing: the tool is tied to that platform and adds nothing to any other data or ML pipeline.
