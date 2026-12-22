# Zimbra/zm-build

> **Build scripts** for the open source edition of Zimbra Collaboration Suite, for administrators.

## The problem
Assembling a mail suite spread across many repositories into a single installer.

## What it actually does
`build.pl` reads the repository lists in `instructions/`, fetches the components and starts packaging.
The spec files in `rpmconf` produce the rpm and deb packages.
`install.sh` and `zmsetup.pl` then install and configure the suite.
Docker development images are provided.

## How it is wired
```mermaid
flowchart TD
  A["build.pl"] --> B["config.build.in"]
  A --> C["FOSS_repo_list.pl"]
  C --> D["FOSS_staging_list.pl"]
  D --> E["bundling-scripts"]
  E --> F["rpmconf/Spec"]
  F --> G["install.sh"]
  G --> H["zmsetup.pl"]
```

## Trying it
```bash
git clone https://github.com/Zimbra/zm-build.git
cd zm-build
./build.pl -h
docker run -it zimbra/zm-base-os:devcore-ubuntu-16.04 bash
```

## Cost and gotchas
Java 8, Ant, Maven, Ruby and Perl required, on old Ubuntu 16.04 or CentOS.
Third-party files come from files.zimbra.com; no licence declared.

## What it is not
It is not a ready-to-use installer: you have to build it.
It only covers the FOSS edition.

## Alternatives
None named in the README.

## For you
Skip, as this is mail server building on old systems, with no link to data.
