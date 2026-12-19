# spring-projects/spring-security

> Java authentication and authorization framework for Spring applications, for back-end developers.

## The problem
Writing authentication, access rights and OAuth2 yourself exposes you to classic vulnerabilities.

## What it actually does
Provides authentication, authorization per web request or per method, per-object permissions (ACL), OAuth2 clients and servers, and CAS, SAML and LDAP integrations. An established authentication is stored in the security context, then the authorization components evaluate access.

## How it is wired
```mermaid
flowchart TD
  A["Application"] --> B["Authentication"]
  B --> C["SecurityContext"]
  C --> D["Method security"]
  C --> E["Web security"]
  D --> F["Access decisions"]
  E --> F
```

## Trying it
```bash
git clone git@github.com:spring-projects/spring-security.git
./gradlew publishToMavenLocal
./gradlew build
```

## Cost and gotchas
Free. Spring Security 6 requires Spring 6 and Java 17 (JDK 17 to build). More than 1,500 open issues. Commercial support is paid.

## What it is not
Not a turnkey solution: it is a library to configure in a Spring application. It is of no use outside the Java ecosystem.

## Alternatives
No alternative named in the README.

## For you
Ignore: without a Java Spring application to secure, it has no use in data, AI or MLOps work.
