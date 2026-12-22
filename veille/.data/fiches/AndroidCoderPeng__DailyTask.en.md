# AndroidCoderPeng/DailyTask

> Android **tool** that automatically clocks in work attendance from a phone left switched on.

## The problem
An employee wants to avoid clocking in themselves morning and evening.

## What it actually does
Launches the time-clock app at the scheduled time, reads the result through a notification or screenshot, sends it by messaging and accepts remote `DT#` commands.

## How it is wired
```mermaid
flowchart TD
  G["gradlew"] --> B["build.gradle"]
  B --> AB["app/build.gradle"]
  K["DailyTask.jks"] --> AB
  AB --> S["app/src Kotlin"]
  S --> APP["application de pointage"]
  S --> MSG["messagerie"]
```

## Trying it
```bash
./gradlew :app:assembleRelease
```

## Cost and gotchas
PolyForm Noncommercial license and no APK provided. Disciplinary or legal risk: the use consists of faking one's presence.

## What it is not
Does not modify the GPS or the time-clock app. The screen must stay on and nothing resumes by itself after a reboot.

## Alternatives
not documented

## For you
Skip it: it serves to deceive an attendance check, with a real professional risk and no technical contribution for data work.
