# shiaho777/web-to-app

> **An Android app that builds APKs** from a website or web project, on the phone.

## The problem
Turning a site into an app usually requires a PC and the Android tools.

## What it actually does
Modifies an APK template, injects configuration and resources, then signs (and exports to AAB for Google Play).
Runs Node.js, PHP, Python, Go or WordPress servers inside the app.
Ships a tool-using agent connected to a model of your choice, and browser extensions.

## How it is wired
```mermaid
flowchart TD
  user["Utilisateur"] --> agent["AgentEngine.kt"]
  agent --> build["ApkBuilder.kt"]
  build --> export["AppExporter.kt"]
  export --> aab["AabExportCoordinator.kt"]
  shell["ShellModeManager.kt"] --> eng["BrowserEngine.kt"]
  shell --> node["NodeService.kt"]
```

## Trying it
No command: install the APK from GitHub Releases (Android 7.0 or later), then "Create" and "Build APK".

## Cost and gotchas
Free; the agent consumes a model key at your expense. Binaries are downloaded on demand.
Fingerprint disguise, TLS impersonation, app cloning and MITM bridge: risks of abuse and of rejection by antivirus software or Google Play.

## What it is not
It is not a simple URL wrapper, nor a classic Android development tool.
The embedded-server types cannot be published on Google Play.

## Alternatives
No alternative named; the README compares itself to Termux.

## For you
Skip: a huge feature surface, a single author, sensitive functions, and no data or MLOps benefit.
