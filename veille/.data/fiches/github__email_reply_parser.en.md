# github/email_reply_parser

> **Ruby library** that extracts the useful text from an email reply, for developers.

## The problem
An email reply drags along quotes and signatures that pollute the text.
Displaying or analysing them as is gives an unreadable result.

## What it actually does
`EmailReplyParser.parse_reply` returns the body of the reply without quoted parts or signatures.
GitHub uses it to display comments created by email.
The tests compare a corpus of emails with expected outputs.

## How it is wired
```mermaid
flowchart TD
  EML["test/emails/*.txt"] --> TST["email_reply_parser_test.rb"]
  TST --> LIB["lib/email_reply_parser.rb"]
  RK["Rakefile"] --> ST["script/test"]
  ST --> TST
  GEM["email_reply_parser.gemspec"] --> LIB
```

## Trying it
```bash
gem install email_reply_parser
rake
```

## Cost and gotchas
Free, MIT license, Ruby required.
Quote headers split over several lines and languages other than English are poorly handled.

## What it is not
It is not a MIME parser: it works on already extracted plain text.
Unusual signatures are not always detected.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it: the idea helps clean an email corpus before a model, but the limits on non-English languages call for testing.
