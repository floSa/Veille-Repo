# achillean/shodan-python

> Official Python client and command line for Shodan, a search engine for connected devices.

## The problem
Querying Shodan data by hand cannot be automated.
You need a client to integrate it into your tools.

## What it actually does
Searches exposed services, looks up IP addresses in bulk and reads the real-time stream.
Manages network alerts, notifications, DNS and bulk data downloads.
The command line exports results to CSV or GeoJSON.

## How it is wired
```mermaid
flowchart TD
  MAIN["shodan/__main__.py"] --> HOST["cli/host.py"]
  MAIN --> ALERT["cli/alert.py"]
  HOST --> CLI["shodan/client.py"]
  CLI --> STR["shodan/stream.py"]
  CLI --> EXC["shodan/exception.py"]
```

## Trying it
```bash
pip install shodan
```

## Cost and gotchas
A Shodan API key is required; quotas depend on the plan, not detailed in the README.
Check the licence before redistributing.

## What it is not
Not a local scanner: the data comes from the Shodan service.
Exploring third-party systems engages your legal liability.

## Alternatives
No alternative named in the README.

## For you
Skip it unless you have a security or exposure inventory assignment: outside common data and AI needs.
