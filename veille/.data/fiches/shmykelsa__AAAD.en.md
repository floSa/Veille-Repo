# shmykelsa/AAAD

> **Android app that installs third-party apps into Android Auto without root.**

## The problem
Since 2018, Google has blocked unofficial applications in Android Auto.

## What it actually does
The user picks an app, AAAD downloads it from its official source and installs it so it shows up in the car.
A paid PRO version lifts the limit of one download per 30 days.

## How it is wired
```mermaid
flowchart TD
  U["Utilisateur"] --> A["Flux AAAD"]
  A --> SEL["Choix de l'app"]
  SEL --> DL["Téléchargement et installation"]
  DL --> AA["Android Auto"]
  A --> PAY["AboutPaymentActivity.kt"]
  PAY --> ST["Stripe"]
  PAY --> FB["Firebase"]
```

## Trying it
No documented command. Download only from GitHub.

## Cost and gotchas
Limited free use, then a PRO purchase; compatibility with Android 14 and later is uncertain.
The README advises disabling Play Protect, which weakens the phone's security.

## What it is not
It is not support for the installed apps, nor a guarantee that they work. Watching videos while driving is dangerous.

## Alternatives
- AA AIO TWEAKER: free option for a rooted phone.

## For you
Skip, because of the security risk and the complete lack of any link to your work.
