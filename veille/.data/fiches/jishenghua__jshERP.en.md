# jishenghua/jshERP

> **Business management ERP**, inventory and accounting, for small companies, documented in Chinese.

## The problem
Small organizations pay a lot for purchasing, sales and inventory management software.

## What it actually does
Java SpringBoot backend with MyBatis, Vue 2.7 frontend with Ant Design Vue.
Covers retail, purchasing, sales, warehouse, finance, production and reports.
The MySQL database is initialized with `jsh_erp.sql`. A hosted offer and paid extensions exist.

## How it is wired
```mermaid
flowchart TD
  PUB["public/index.html"] --> MAIN["src/main.js"]
  MAIN --> APP["App.vue"]
  SET["defaultSettings.js"] --> APP
  APP --> BSRC["jshERP-boot/src"]
  SQL["jsh_erp.sql"] --> BSRC
  POM["pom.xml"] --> BSRC
```

## Trying it
No documented command; the README refers to an online deployment tutorial.

## Cost and gotchas
You need JDK 1.8, Maven, MySQL 8, Redis, Nginx and Node. The default accounts (password 123456) must be changed immediately.
The hosted version is advertised at 198 yuan per year.

## What it is not
Not yet a complete ERP: only inventory, finance and production are announced.
Old foundation (SpringBoot 2.0.0).

## Alternatives
None named in the README.

## For you
Out of scope, on a dated foundation; interesting only as a demonstration business dataset.
