# samyak2403/RepoStore

> **Android store** that installs and updates APKs published in GitHub releases.

## The problem
Finding the repositories that ship an installable APK and tracking their updates is done by hand.

## What it actually does
Queries the GitHub search API and keeps only repositories whose latest release contains an APK.
Downloads, hands installation to the system and reports updates.
Optional GitHub login to go from 60 to 5,000 requests per hour.

## How it is wired
```mermaid
flowchart TD
  SG["settings.gradle.kts"] --> AB["app/build.gradle.kts"]
  AB --> AS["app/src"]
  AS --> GS["GitCore/src API GitHub"]
  ENV[".env.example"] --> GS
  FM["fastlane/metadata"] --> RL["app/release"]
```

## Trying it
No command documented: download the APK, or fill in `CLIENT_ID` in `GitHubAuth.kt` for GitHub login.

## Cost and gotchas
Android 8.0 minimum. Without login, the GitHub quota runs out quickly.
The token is stored in SharedPreferences.

## What it is not
It is not a vetted catalogue: no APK is checked, installation is at your own risk.

## Alternatives
None cited in the README.

## For you
Skip, since it is an Android app distribution client with no data or AI use.
