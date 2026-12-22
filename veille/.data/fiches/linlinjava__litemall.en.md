# linlinjava/litemall

> **Small online shop** with Spring Boot, Vue and a WeChat mini program, for learning.

## The problem
Understanding a complete online store requires an example connecting back end, administration and clients.

## What it actually does
Offers catalogue, cart, orders, coupons, group buying and after-sales, plus an admin panel (members, products, promotions, statistics). The multi-module Maven back end exposes separate APIs for customers and admin, on MySQL.

## How it is wired
```mermaid
flowchart TD
  WX["litemall-wx"] --> A["litemall-wx-api"]
  AD["litemall-admin"] --> B["litemall-admin-api"]
  A --> C["litemall-core"]
  B --> C
  C --> DB["litemall-db"]
  AL["litemall-all"] --> A
  AL --> B
```

## Trying it
```bash
cd litemall
mvn install
mvn clean package
java -Dfile.encoding=UTF-8 -jar litemall-all/target/litemall-all-0.1.0-exec.jar
```

## Cost and gotchas
You need JDK 1.8+, Maven, Node, MySQL and the SQL scripts to import. WeChat login and payment require developer configuration.

## What it is not
Not a ready-to-use product: the README intends it for learning, calls it unfinished and disclaims all responsibility. The documentation is under a separate no-derivatives licence.

## Alternatives
- Taro_Mall: multi-platform variant built on this back end.
- Flutter_Mall: shop in Flutter, mentioned in the README.

## For you
Skip it, since it is a Java and WeChat practice project that brings nothing for data or MLOps.
