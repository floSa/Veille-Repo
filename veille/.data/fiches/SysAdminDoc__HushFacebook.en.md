# SysAdminDoc/HushFacebook

> Morphe patches for the Facebook Android app, hiding ads and suggested content.

## The problem
The Facebook app shows ads, suggested posts and Reels that cannot be turned off.

## What it actually does
A set of 133 patches (v0.28.0) applied by Morphe Manager to your Facebook APK. It removes ads and suggested content, lets you save reels, videos and photos, opens links in your browser and reduces telemetry. A dedicated settings screen is added inside the app.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A["APK Facebook (APKMirror)"] --> B["Morphe Manager"]
  C["Patches Hushfacebook (.mpp)"] --> B
  B --> D["Facebook patché"]
  D --> E["Écran de réglages Hushfacebook"]
```

## Trying it
Add the source in Morphe Manager: `https://morphe.software/add-source?github=SysAdminDoc%2FHushfacebook`, then open the Facebook APK and patch with the default selection.

## Cost and gotchas
Free. You must back up your signing key after the first patch, otherwise an update forces you to uninstall Facebook and lose its data. The supported Facebook builds are specific. Building from source is possible with JDK 17, the Android SDK and a GitHub token.

## What it is not
Not affiliated with Meta or Morphe. Meta's terms forbid modifying its apps: the README admits the account could be suspended. Ads are still sent by Meta, only hidden.

## Alternatives
No alternative named in the README.

## For you
Ignore: a patch for a consumer mobile app, unrelated to data, AI or MLOps, and with a risk for the account.
