# openedx/edx-platform

> **Online course platform: authoring in Studio and delivery to learners.**

## The problem
Offering training at scale requires an authoring tool, learner tracking and delivery.

## What it actually does
Django monolith with two services, CMS to create courses and LMS to deliver them, sharing common code and content storage. The recent interfaces are React micro-frontends to be run separately.

## How it is wired
```mermaid
flowchart TD
  lms["lms/djangoapps"] --> core["openedx/core"]
  cms["cms/djangoapps"] --> core
  lms --> common["common/djangoapps"]
  cms --> store["xmodule/modulestore"]
  lms --> store
  env["lms/envs et cms/envs"] --> lms
```

## Trying it
```bash
./manage.py lms migrate
./manage.py lms runserver 18000
./manage.py cms runserver 18010
```

## Cost and gotchas
MySQL 8, Mongo 7, Memcached, Python 3.12, Ubuntu 24.04. The README deems operation not simple and recommends Tutor or a provider, which will be paid. AGPL-3.0.

## What it is not
Not a standalone application: without the micro-frontends, the interface is nearly absent. Bare-metal installation is poorly documented.

## Alternatives
- Tutor: not another product but the recommended Docker distribution.

## For you
Skip unless you have a training platform project: the operating cost far exceeds a modest internal need.
