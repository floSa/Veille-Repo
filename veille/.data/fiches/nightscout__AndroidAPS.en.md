# nightscout/AndroidAPS

> **An Android application for automated insulin delivery, for equipped people with diabetes.**

## The problem
Continuously adjusting insulin according to blood glucose is a permanent burden for the patient.

## What it actually does
Receives blood glucose and treatment status, computes a recommendation and commands a pump.
Displays status, history and alarms, including on a watch.
Several pumps are integrated and Nightscout is supported.

## How it is wired
Cautious diagram: the core loop has not been inspected.
```mermaid
flowchart TD
  U["MainActivity.kt"] --> H["HistoryBrowseActivity.kt"]
  RS["DanaRSService.kt"] --> BUS["RxBus.kt"]
  MT["MedtrumService.kt"] --> BUS
  IA["InsightAlertService.kt"] --> IC["InsightConnectionService.kt"]
  IC --> PUMP["pompe à insuline"]
```

## Trying it
No command documented. The README points to https://wiki.aaps.app.

## Cost and gotchas
Free, but a compatible sensor and pump are necessary.
A form is requested after three days of use; AI-generated contributions are refused.

## What it is not
It is not a turnkey medical device for sale; the README documents no certification.
An installation mistake has health consequences.

## Alternatives
None named in the README.

## For you
Skip it unless you have a supervised personal medical need, since it is neither a dataset nor a field for experimentation.
