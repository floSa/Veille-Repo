# ury-erp/pos

> **A web point of sale** for restaurants on ERPNext and Frappe: tables, menus, orders, payment.

## The problem
A restaurant needs to take orders and payments at the counter and in the dining room.

## What it actually does
Vue interface built by Vite, served by Frappe.
Till opening and closing, table and menu selection, dine-in, delivery or takeaway orders.
Receipt printing with QZ.

## How it is wired
```mermaid
flowchart TD
  HK["ury_pos/hooks.py"] --> UH["www/urypos.html"]
  VC["vite.config.js"] --> UH
  MJ["main.js"] --> AV["App.vue"]
  AV --> RT["router/index.js"]
  RT --> CT["Cart.vue"]
  CT --> FS["frappeSdk.js"]
  CT --> PQ["PrintWithQz.js"]
```

## Trying it
No command in the README; it points to the installation guide, URY first.

## Cost and gotchas
You need to install ERPNext and URY. Unmaintained repository: the code has moved to URY.

## What it is not
It is no longer the active version.
No backward compatibility is guaranteed.

## Alternatives
- URY: the announced new home of the project.

## For you
Skip: restaurant point of sale and a repository abandoned in favour of URY.
