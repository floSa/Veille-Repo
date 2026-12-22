# liferay/liferay-portal

> **Digital experience platform** in Java, for companies building portals and business sites.

## The problem
Building a portal with accounts, commerce and content requires assembling many building blocks.

## What it actually does
Provides Liferay DXP, with hundreds of OSGi modules.
The excerpts analysed show accessibility, accounts, batch tasks, commerce, archived Solr search and a cloud operator.
The build produces a Tomcat bundle.

## How it is wired
```mermaid
flowchart TD
  U["Utilisateur"] --> ACC["Accessibility menu"]
  IMP["Import task service"] --> EXP["Export task service"]
  AD["Search adapter"] --> DOC["Document executor"]
  AD --> CL["Solr client manager"]
  RET["Return authorization"] --> ORD["Commerce orders"]
```

## Trying it
```bash
git clone https://github.com/<your-github-user>/liferay-portal
cd liferay-portal
ant all
../bundles/tomcat-<version>/bin/startup.sh
```

## Cost and gotchas
JDK 21 and Ant 1.10.14 required. The free tier requires registration; SAML, MFA and large-scale clustering are in the Enterprise subscription. The README does not quantify the memory needed.

## What it is not
Not a small framework: the repository is huge to build.
The exact licence still needs checking.

## Alternatives
No alternative named in the README.

## For you
Skip it: a Java enterprise portal with no data or AI feature highlighted.
