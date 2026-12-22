# newbee-ltd/newbee-mall-vue3-app

> **Mobile shop in Vue 3**, a project for learning web development with a separate API.

## The problem
Front-end tutorials rarely show a complete purchase journey connected to a real back end.

## What it actually does
Commerce interface: home, categories, search, cart, orders and addresses.
Vue 3, Vue-Router, Pinia and Vant.
The pages call the `src/service` modules to reach the API.
Accompanies a course series in Chinese.

## How it is wired
```mermaid
flowchart TD
  HTML["index.html"] --> MAIN["src/main.js"]
  MAIN --> APP["App.vue"]
  MAIN --> ROUTER["src/router"]
  ROUTER --> VIEWS["src/views"]
  VIEWS --> COMP["src/components"]
  VIEWS --> SERV["src/service"]
```

## Trying it
No command documented in the README: it points to an online demo and the courses.

## Cost and gotchas
Free (GPL-3.0). The newbee-mall-api has to be deployed separately. Last push in May 2023.

## What it is not
This repository contains neither a back end nor an admin interface.
It is not a production-ready shop.

## Alternatives
- newbee-mall-vue-app: the Vue 2 version.
- newbee-mall: a monolithic Spring Boot version.

## For you
Skip it: an old e-commerce front-end exercise, unrelated to data or AI.
