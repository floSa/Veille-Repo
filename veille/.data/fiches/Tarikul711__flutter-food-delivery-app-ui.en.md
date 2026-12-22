# Tarikul711/flutter-food-delivery-app-ui

> **A Flutter mockup of a food delivery app, with no server.**

## The problem
Starting a meal ordering interface from a blank page.

## What it actually does
Login, home, dish detail and order screens.
Menu widgets and animated transitions.
No backend. Stated to be unfinished.

## How it is wired
```mermaid
flowchart TD
  M["lib/main.dart"] --> S["SignInPage.dart"]
  M --> H["HomePage.dart"]
  H --> B["BestFoodWidget.dart"]
  H --> N["BottomNavBarWidget.dart"]
  H --> D["FoodDetailsPage.dart"]
  D --> O["FoodOrderPage.dart"]
```

## Trying it
No documented command.

## Cost and gotchas
Flutter SDK required. With no declared license, reusing the code is not permitted by default.

## What it is not
It is not a working delivery app: no payment or real data.

## Alternatives
None named in the README.

## For you
Skip it: an unfinished mockup, unlicensed and unrelated to your topics.
