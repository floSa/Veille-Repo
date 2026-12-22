# dgl/cgiirc

> **Perl web gateway** to access IRC from a browser.

## The problem
A restrictive firewall or a site without a dedicated client prevents using IRC.

## What it actually does
CGI scripts rely on Perl modules to talk to the IRC server, and serve a chosen interface (with or without JavaScript). Configuration goes through `cgiirc.config` and format files.

## How it is wired
```mermaid
flowchart TD
  CFG["cgiirc.config"] --> CGI["irc.cgi"]
  CGI --> IRC["modules/IRC.pm"]
  IRC --> CMD["Command.pm"]
  IRC --> EVT["Event.pm"]
  CGI --> UI["interfaces/default.pm"]
  UI --> CSS["style-default.css"]
```

## Trying it
No documented command: edit `cgiirc.config`, copy the files into `cgi-bin`, check permissions and open `irc.cgi`.

## Cost and gotchas
A Unix server with CGI and Perl 5.004+ is required. Each user takes one web process and one Perl process, hence a lot of memory.

## What it is not
It is neither an IRC server nor a bouncer. Old CGI architecture, no license recognized by GitHub.

## Alternatives
No alternative named in the README.

## For you
Skip it: dated technology, memory-hungry and unrelated to data or AI work.
