# jordansissel/fpm

> **Package factory** for deb, rpm and others, without learning each native format.

## The problem
Creating a package for Debian and for RHEL imposes two systems, two policies and two toolsets.

## What it actually does
It reads a source (folder, gem, Python module, npm, tar, existing package) and writes a target.
Targets range from deb and rpm to FreeBSD, pacman, Solaris, tar and macOS `.pkg`.
It lets you retouch a package: files, metadata, dependencies, maintenance scripts.
ERB templates are used to write the control files.

## How it is wired
```mermaid
flowchart TD
  bin["bin/fpm"] --> cmd["lib/fpm/command.rb"]
  cmd --> pkg["lib/fpm/package.rb"]
  dir["package/dir.rb"] --> pkg
  py["package/python.rb"] --> pkg
  pkg --> deb["package/deb.rb"]
  pkg --> rpm["package/rpm.rb"]
  deb --> tpl["templates/*.erb"]
```

## Trying it
No command in the README: it refers to the installation guide and the documentation on fpm.readthedocs.io.

## Cost and gotchas
Free. It is a Ruby tool distributed as a gem: you need Ruby on the build machine.
The license is not recognized by GitHub, and 786 issues are open.

## What it is not
Not a package repository nor a deployment tool.
The packages produced do not necessarily follow the distributions' official packaging rules.

## Alternatives
None cited in the README.

## For you
Keep in mind: useful for delivering an internal agent or tool as deb or rpm on servers without containers; otherwise Docker or a wheel is enough.
