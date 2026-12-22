# FIRST-Tech-Challenge/FtcRobotController

> Official **Android SDK** for driving the robots of the FIRST Tech Challenge competition.

## The problem
Teams need a common application to control their robot during the season.

## What it actually does
Teams write OpModes in Java in `TeamCode`, starting from the supplied examples.
An annotation processor registers them for the controller application.
Blocks and OnBot Java allow programming without Android Studio; vision features such as AprilTag are included.

## How it is wired
```mermaid
flowchart TD
  samples["external/samples"] --> team["TeamCode"]
  team --> ann["OpModeAnnotationProcessor.jar"]
  act["FtcRobotControllerActivity.java"] --> reg["FtcOpModeRegister.java"]
  reg --> team
  build["build.gradle"] --> dep["build.dependencies.gradle"]
```

## Trying it
No command written: clone the repository and import it into Android Studio.

## Cost and gotchas
Free, but the robot and control hardware have to be bought. Android Studio Narwhal 3 minimum.
Version 12.0 breaks old AprilTag OpModes.

## What it is not
It is not a general-purpose robotics framework: it is tied to the current season.

## Alternatives
No alternative named in the README.

## For you
Skip unless you take part in the competition.
