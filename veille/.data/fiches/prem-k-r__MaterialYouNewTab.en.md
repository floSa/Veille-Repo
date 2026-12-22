# prem-k-r/MaterialYouNewTab

> **Extension that replaces the New Tab page with a customizable dashboard.**

## The problem
The default New Tab page offers little customization and often mixes in ads and suggestions.

## What it actually does
Multi-engine search with voice input, themes, wallpapers and clock.
Weather, shortcuts, to-do list, bookmarks and links to AI assistants.
Works on Chromium and Firefox, with settings backup.

## How it is wired
```mermaid
flowchart TD
  MF["manifest.json"] --> IX["index.html"]
  IX --> SC["script.js"]
  SC --> TH["theme.js et wallpaper.js"]
  SC --> WG["clock, weather, todo"]
  SC --> LG["languages.js"]
  SC --> SL["save-load-states.js"]
```

## Trying it
```bash
git clone https://github.com/prem-k-r/MaterialYouNewTab.git
```
Then load the unpacked folder from the extensions page.

## Cost and gotchas
Free, with no tracker according to the README. Opera does not allow replacing the new tab. Weather and images come from external services.

## What it is not
It is not a durable task manager: tasks are cleared every day. The manual Firefox installation is temporary.

## Alternatives
No alternative named in the README.

## For you
Skip it, since it is a browser comfort unrelated to your job.
