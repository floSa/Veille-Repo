# adobe/react-spectrum

> **React libraries** of accessible components, Adobe-styled or unstyled, for UI developers.

## The problem
Making a home-grown component accessible to keyboards and screen readers is long and full of traps.

## What it actually does
React Aria provides unstyled behaviours and components.
React Stately manages state; React Spectrum adds Adobe's design.
Internationalisation libraries cover more than 30 languages and right-to-left writing.

## How it is wired
```mermaid
flowchart TD
  ARIA["react-aria"] --> RAC["react-aria-components"]
  RAC --> RSP["@react-spectrum"]
  ADOBE["@adobe"] --> RSP
  RAC --> ST["starters"]
  RSP --> EX["examples"]
  RSP --> SB[".storybook"]
```

## Trying it
No command documented in the README, which points to each library's website.

## Cost and gotchas
Free, Apache-2.0. You need a React project; choosing between the three libraries is not trivial.

## What it is not
Not usable from Python, Streamlit or Gradio.
React Spectrum imposes Adobe's visual language.

## Alternatives
No alternative named in the README.

## For you
Watch: useful if you are building a React interface for an AI product, pointless for pure backend work.
