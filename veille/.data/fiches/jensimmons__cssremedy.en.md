# jensimmons/cssremedy

> Modern **base stylesheet** for web developers, still at the experimental stage.

## The problem
Browsers' default styles keep old choices for compatibility.

## What it actually does
Offers `remedy.css`, a broad-use foundation.
`reminders.css` contains optional settings, to be examined case by case.
Specialized files such as `quotes.css` complete it.

## How it is wired
```mermaid
flowchart TD
  UA["UA_stylesheets"] --> RM["css/remedy.css"]
  OR["Other_resets"] --> RM
  RM --> RE["css/reminders.css"]
  RM --> QU["css/quotes.css"]
  TH["test/test.html"] --> RM
```

## Trying it
No documented command: read the CSS files.

## Cost and gotchas
Free, MPL-2.0. The README itself says the project is not ready for real use, and the last push dates from 2022.

## What it is not
Not a CSS framework nor a theme.
Not to be integrated as is into another framework, according to the authors.

## Alternatives
Normalize, Sanitize and Reboot are cited as inspirations; the README does not recommend them as replacements.

## For you
Skip: a stalled CSS draft, no value for data interfaces.
