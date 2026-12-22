# JoeBidenWhatAreYouHiding/kx

> **Kaiserredux mod** for Hearts of Iron IV, installed manually by players from GitHub.

## The problem
Players want the GitHub version of the mod without going through the Steam Workshop.
Manual updating by archive is tedious.

## What it actually does
Provides the files of a mod: rules, focuses, events, map, interface, texts and sounds.
Installation consists of copying the contents into an empty mod created by the game launcher.
Cloning via GitHub Desktop allows one-click updating.

## How it is wired
```mermaid
flowchart TD
  DE["descriptor.mod"] --> HO["Lanceur Hearts of Iron IV"]
  HO --> HI["history pays et unités"]
  MA["map carte"] --> HI
  HI --> CO["common focus et décisions"]
  CO --> EV["events événements"]
  EV --> LO["localisation textes"]
  CO --> IF["interface écrans"]
```

## Trying it
```bash
git clone https://github.com/JoeBidenWhatAreYouHiding/kx.git
```
The clone goes into the mod folder in Documents, not into the Steam mod folder.

## Cost and gotchas
You have to own Hearts of Iron IV. The descriptor file may need editing if the Documents folder is elsewhere.

## What it is not
It is neither a standalone game nor a generic modding tool.
No license is declared, so no reuse of the content is to be presumed.

## Alternatives
No alternative named in the README.

## For you
Skip: video game content, nothing to transfer to a data or AI project.
