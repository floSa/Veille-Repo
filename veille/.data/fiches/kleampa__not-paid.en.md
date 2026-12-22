# kleampa/not-paid

> **Retaliation script** that gradually erases the website of a client who has not paid.

## The problem
An unpaid contractor looks for leverage after delivery.

## What it actually does
A JavaScript file compares the date to `due_date` and `days_deadline`.
Each day it reduces the opacity of the `body` until the site is invisible.

## How it is wired
```mermaid
flowchart TD
  HEAD["balise head"] --> JS["not-paid.js"]
  DD["due_date"] --> JS
  DL["days_deadline"] --> JS
  JS --> BODY["opacité du body"]
  README["README.md"] --> JS
```

## Trying it
No documented command: load `not-paid.js` in the `head` of the page.
```javascript
var due_date = new Date('2017-02-27');
var days_deadline = 60;
```

## Cost and gotchas
Sabotaging a delivered site can engage your legal liability, even with an unpaid invoice.
The script can be seen and removed in a few seconds.

## What it is not
Not a means of debt collection.
Contributions are refused.

## Alternatives
No alternative repository named; the README only cites ports.

## For you
Skip: this is sabotage hidden in a deliverable, never to be put into production.
