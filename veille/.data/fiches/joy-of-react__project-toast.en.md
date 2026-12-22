# joy-of-react/project-toast

> **React course exercise**: build a stackable, accessible notification component.

## The problem
Notifications look simple but raise questions of state, keyboard and screen reader.

## What it actually does
A Parcel project to complete in six exercises: form, preview, stack, context, accessibility, custom hook.
Requires the Escape key to close everything and ARIA attributes.

## How it is wired
```mermaid
flowchart TD
I["src/index.js"] --> A["App.js"]
A --> P["ToastPlayground"]
P --> S["ToastShelf"]
S --> T["Toast"]
T --> V["VisuallyHidden"]
```

## Trying it
```bash
npm install
npm run dev
```

## Cost and gotchas
Solution videos are on the Joy of React course platform.
Known Parcel reload errors; delete `.parcel-cache` if needed.

## What it is not
Not a notification library to install.
The starter code is deliberately incomplete.

## Alternatives
None named for notifications; the README cites Next.js or React Router as frameworks in real conditions.

## For you
Skip unless you are learning React, because it is only teaching material.
