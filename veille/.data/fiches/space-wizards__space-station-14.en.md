# space-wizards/space-station-14

> Multiplayer game, a remake of Space Station 13, with its content and engine in C#.

## The problem
Hosting or creating content for this game requires the full code. Players, for their part, go through Steam or the standalone download.

## What it actually does
The client and server load this repo's content package on the Robust Toolbox engine. It covers game systems such as storage, atmosphere, cargo, chemistry and access. Shared logic lets the client predict actions.

## How it is wired
```mermaid
flowchart TD
  C["Content.Client/Program.cs"] --> UI["StorageUIController.cs"]
  UI --> SH["SharedStorageSystem.cs"]
  SH --> ST["StorageComponent.cs"]
  CMD["StorageCommand.cs"] --> SH
  V["StorageVoiceControlSystem.cs"] --> SH
```

## Trying it
```bash
git clone https://github.com/space-wizards/space-station-14.git
cd space-station-14
python RUN_THIS.py
dotnet build
```

## Cost and gotchas
.NET SDK and Python required, with submodules to initialise. AI-generated contributions are rejected.

## What it is not
It is not a general-purpose engine. The volume of open issues (more than 4,000) reflects the size of the undertaking.

## Alternatives
None named in the README.

## For you
Skip: a game, which moreover rejects AI-assisted contributions, unrelated to your work.
