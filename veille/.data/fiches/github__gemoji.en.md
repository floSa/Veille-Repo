# github/gemoji

> **Ruby library** mapping emoji names to Unicode characters, for web applications.

## The problem
Converting codes like `:cat:` into characters requires an up-to-date table.

## What it actually does
Loads `db/emoji.json` and exposes each entry by alias or by character.
Lets you add custom emoji with their images.

## How it is wired
```mermaid
flowchart TD
  GEM["lib/gemoji.rb"] --> EMO["lib/emoji.rb"]
  EMO --> CHR["emoji/character.rb"]
  EMO --> JSON["db/emoji.json"]
  PARSE["emoji-test-parser.rb"] --> DUMP["db/dump.rb"]
  DUMP --> JSON
  ET["test/emoji_test.rb"] --> EMO
```

## Trying it
```ruby
gem 'gemoji'
Emoji.find_by_alias("cat").raw
```

## Cost and gotchas
Free, Ruby required. You must supply the images for custom emoji.

## What it is not
Neither an image pack nor a UI picker.

## Alternatives
None named in the README.

## For you
Ruby and emoji: skip, except for its JSON file if you clean text.
