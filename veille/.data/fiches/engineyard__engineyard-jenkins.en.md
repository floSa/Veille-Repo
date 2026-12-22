# engineyard/engineyard-jenkins

> **Obsolete gem linking Jenkins to Engine Yard AppCloud**, for continuous integration of Rails applications.

## The problem
Testing on a machine different from production hides environment differences.

## What it actually does
Installs a Jenkins server on AppCloud.
Turns environments suffixed _ci into Jenkins slaves and creates one job per application.
Deprecated in favor of eycloud-app-jenkins.

## How it is wired
```mermaid
flowchart TD
  BIN["bin/ey-jenkins"] --> CLIRB["cli.rb"]
  CLIRB --> MAINRB["engineyard-jenkins.rb"]
  MAINRB --> ENV["appcloud_env.rb"]
  FEA["features/install.feature"] --> BIN
  SPEC["appcloud_env_spec.rb"] --> ENV
```

## Trying it
```bash
gem install engineyard-jenkins
ey-jenkins install_server
ey-jenkins install .
```

## Cost and gotchas
An Engine Yard AppCloud account and Ruby required. Last push in 2012.

## What it is not
It is not a current Jenkins plugin.
It is no longer a supported project.

## Alternatives
- eycloud-app-jenkins: the successor designated by the README.

## For you
Skip it: a tool abandoned for more than ten years and tied to a particular service.
