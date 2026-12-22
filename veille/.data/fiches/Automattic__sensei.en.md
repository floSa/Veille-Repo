# Automattic/sensei

> WordPress plugin to create and sell online courses with quizzes and student tracking.

## The problem
WordPress does not natively handle courses, enrollments or progress. A dedicated training system is needed.

## What it actually does
Manages courses, lessons, quizzes, enrollments and progress reports, with the block editor.
Offers a distraction-free learning mode, guest access and a student-side preview.
Sales, timed quizzes and advanced groups are in Sensei Pro.

## How it is wired
```mermaid
flowchart TD
  MAIN["sensei-lms.php"] --> INC["includes"]
  INC --> BLK["includes/blocks"]
  INC --> ADM["includes/admin"]
  INC --> DP["includes/data-port"]
  INC --> TPL["templates"]
  THM["themes/sensei-course-theme"] --> TPL
  UT["tests/unit-tests"] --> INC
```

## Trying it
No command documented: install from the WordPress admin (Plugins, Add New, search "Sensei LMS") or drop the folder into `wp-content/plugins/`.

## Cost and gotchas
You need a WordPress site (PHP) and its hosting. The free version is limited: monetization goes through Sensei Pro, which is paid.

## What it is not
It is not a standalone platform nor a library reusable outside WordPress. The repository has more than 700 open issues.

## Alternatives
No alternative named in the README.

## For you
Skip it: a WordPress LMS brings nothing to data, AI or MLOps work, unless you sell training.
