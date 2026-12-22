# fluttercandies/extended_text_field

> **Enhanced Flutter text field** with inline images, mentions and a custom selection toolbar.

## The problem
The official `TextField` handles text mixed with images poorly and does not build mentions.

## What it actually does
Turns patterns such as `@nom` into special spans, with inserted images and widgets.
Copies the real value of the text.
Lets you block the system keyboard to plug in a custom keyboard.

## How it is wired
```mermaid
flowchart TD
  E["extended_text_field.dart"] --> TF["text_field.dart"]
  TF --> ET["editable_text.dart"]
  ET --> R["rendering/editable.dart"]
  TF --> S["text_selection.dart"]
  B["keyboard/binding.dart"] --> F["focus_node.dart"]
```

## Trying it
```yaml
dependencies:
  extended_text_field: 11.0.1-ohos
```
HarmonyOS variant indicated by the README.

## Cost and gotchas
Actual requirement: Flutter. The code derives from a copy of the official sources, to be resynchronised with each Flutter version.

## What it is not
Not a complete rich text editor. Special texts are not handled in right-to-left writing or in obscured mode.

## Alternatives
None named in the README, apart from the official `TextField`.

## For you
Ignore it: a mobile interface component, unrelated to data.
