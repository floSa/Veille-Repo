# brettwooldridge/HikariCP

> **Lightweight JDBC connection pool** for Java applications querying databases.

## The problem
Opening a connection for every query is expensive and saturates the database.

## What it actually does
It maintains a tunable pool (size, lifetime, timeouts, keepalive) and detects leaks.
Connections are stored in `ConcurrentBag` and returned through generated proxies.
Prometheus or Micrometer metrics; no query cache, by choice.

## How it is wired
```mermaid
flowchart TD
  C["HikariConfig.java"] --> D["HikariDataSource.java"]
  D --> P["HikariPool.java"]
  P --> B["ConcurrentBag.java"]
  B --> E["PoolEntry.java"]
  E --> X["ProxyConnection.java"]
  P --> M["IMetricsTracker.java"]
```

## Trying it
No documented command: add the Maven dependency `com.zaxxer:HikariCP:7.1.0`.

## Cost and gotchas
Java 11 or later. Configure TCP keepalive to avoid an empty pool that does not recover. NTP-synchronized clock required.

## What it is not
Not an ORM nor a `PreparedStatement` cache.
Useless outside the JVM.

## Alternatives
undocumented

## For you
Watch it: a reference to know if a data service runs on the JVM; in Python, off topic.
