# shadaj/slinky

> **Framework** for writing React applications in Scala, for Scala developers.

## The problem
Using React from Scala.js requires facades and type conversions.
Without tooling, the code differs greatly from ES6.

## What it actually does
It lets you write React components in Scala with an API close to React's.
It automatically converts types to other React libraries.
It targets the web, React Native, React 360 and Electron, with hot reloading.

## How it is wired
```mermaid
flowchart TD
  CO["Component.scala"] --> RE["facade/React.scala"]
  WEB["ReactDOM.scala"] --> CO
  NAT["native/View.scala"] --> CO
  HOT["ReactProxy.scala"] --> RW["readWrite"]
  GEN["Generator.scala"] --> WEB
  TS["tests"] --> CO
```

## Trying it
No command documented in the README, which points to slinky.dev.

## Cost and gotchas
Free, MIT. Last push in March 2025.
Getting started goes through the external site.

## What it is not
It is not a replacement for React: it builds on it.
It is not a server framework.

## Alternatives
No alternative named in the README.

## For you
Skip: unless an interface has to be written in Scala, which is rare in data.
