# aws/amazon-chime-sdk-ios

> **AWS iOS SDK** to add audio calls, video and screen sharing to an application.

## The problem
Building mobile video conferencing yourself requires a media server and fine-grained device management.

## What it actually does
Connects to meeting sessions created in your AWS account.
Handles microphone, camera, speakers, mute, active speaker and content sharing.
Offers a background blur and replacement module, and metrics.
Installs through CocoaPods, SPM or binaries.

## How it is wired
```mermaid
flowchart TD
  POD["AmazonChimeSDK.podspec"] --> CORE["AmazonChimeSDK sources"]
  ML["modèle tflite"] --> CORE
  TST["AmazonChimeSDKTests"] --> CORE
  DEMO["AmazonChimeSDKDemo"] --> CORE
  BRD["DemoBroadcast"] --> DEMO
  CORE --> DOC["docs"]
```

## Trying it
```bash
git clone git@github.com:aws/amazon-chime-sdk-ios.git
pod install --repo-update
```

## Cost and gotchas
AWS account and billed meeting infrastructure; the demo requires deploying the JS SDK's serverless stack.
The `development` branch may not compile.

## What it is not
Not a ready-to-use or standalone meeting application.
Not usable without the Amazon Chime service.

## Alternatives
None cited in the README.

## For you
Skip: a mobile video SDK tied to AWS, unrelated to data work.
