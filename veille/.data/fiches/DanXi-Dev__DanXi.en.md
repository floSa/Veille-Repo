# DanXi-Dev/DanXi

> **Flutter app** bringing together campus services for students of Fudan University.

## The problem
Campus card, timetable, free rooms and grades are scattered across several university services.

## What it actually does
It shows card balance and spending, canteen crowding, empty rooms, courses, exams, grade average, shuttles and a forum. It signs in through Fudan authentication and keeps cookies locally.

## How it is wired
```mermaid
flowchart TD
  main["lib/main.dart"] --> home["home_page.dart"]
  home --> feat["feature_registers.dart"]
  feat --> ecard["ecard_repository.dart"]
  ecard --> uis["uis_login_tool.dart"]
  uis --> cookie["persistent_cookie_jar.dart"]
  home --> forum["forum_repository.dart"]
```

## Trying it
```shell
flutter pub get
flutter pub global activate intl_utils
dart run intl_utils:generate
dart run build_runner build
```

## Cost and gotchas
A Fudan account is required. On Linux, libsecret, gtk3 and wpewebkit are needed, and the web view may stay black on some AMD GPUs.

## What it is not
Not a generic university app: it is made for the services of a single institution.

## Alternatives
None named in the README.

## For you
Skip it: without a Fudan account the app is useless, and the code brings nothing to data work.
