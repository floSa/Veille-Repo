# airbnb/synapse

> Airbnb's service discovery **daemon**, which configures a local proxy on each machine.

## The problem
In the cloud, you cannot reconfigure the network to fail over to a backup server, and DNS converges slowly.

## What it actually does
Watches sources (Zookeeper, Docker, EC2 tags, Marathon) to find available servers.
Rewrites the HAProxy configuration, or NGINX's through a plugin; the application talks to a local port.
Falls back to default servers if discovery returns nothing.

## How it is wired
```mermaid
flowchart TD
  BN["bin/synapse"] --> LS["lib/synapse.rb"]
  SC["config/synapse.conf.json"] --> LS
  LS --> BA["lib/synapse/base.rb"]
  LS --> CG["config_generator.rb"]
  CG --> AT["atomic.rb"]
```

## Trying it
```bash
gem install synapse --install-dir /opt/smartstack/synapse --no-ri --no-rdoc
/opt/smartstack/synapse/bin/synapse --help
```

## Cost and gotchas
Free. Requires Ruby and HAProxy or NGINX, plus the discovery source.
No push since October 2023; the installation options date from Ruby 1.x.

## What it is not
Not a service registry: it consumes the information, it does not record it.
Not a proxy in itself.

## Alternatives
None named in the README apart from DNS round-robin, ELB and Zookeeper, deemed insufficient.

## For you
Skip: an old infrastructure tool; a new MLOps deployment relies on the orchestrator's discovery.
