# T-Auto/dsh-ops

> Plugin for the DSH (DeepSeek Harness) application that adds more token-efficient tools.

## The problem
The default tools of a coding agent consume many tokens, with repeated rounds of calls.

## What it actually does
The README is in Chinese. It announces extra "ops" tools that hide some of the official tools, dynamic loading of specialized tools, a bash provided for Windows (about 100 MB) and a trajectory preset to call several tools at once. It adds about 1,000 tokens to the system prompt, which can be disabled.

## How it is wired
```mermaid
flowchart TD
  A["Application DSH"] --> B["Plugin dsh-ops"]
  B --> C["Outils ops (toujours chargés)"]
  B --> D["Chargement dynamique"]
  B --> E["Bash niubash (Windows)"]
  B --> F["PTC SDK (18 API)"]
```

## Trying it
```bash
npx --yes dsh-ops@latest install --profile desktop
npx --yes dsh-ops@latest status --profile desktop
npx --yes dsh-ops@latest uninstall --profile desktop
```

## Cost and gotchas
Free, but it assumes the DSH application and its CLI are already installed. The plugin depends on a range of DSH versions. The announced token savings are not measured in the README. Loading the Windows bash adds a third-party load.

## What it is not
Not an agent or a framework: a plugin for a single host. It is not compatible with other coding assistants.

## Alternatives
No alternative named in the README (dsh-live-compact is a complementary plugin).

## For you
Ignore: it is only useful if you use DSH; otherwise no link with your data or MLOps work.
