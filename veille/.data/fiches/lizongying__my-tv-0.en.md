# lizongying/my-tv-0

> **Android television player** with configurable video sources, for TVs and phones.

## The problem
You need a player that can be driven by remote control for your own channel lists.

## What it actually does
Reads lists in txt, m3u or json format, local or remote.
`MainActivity` assembles playback, channel list and settings; a built-in server allows remote configuration via QR code.
Handles favourites, programme guide and proxy.

## How it is wired
```mermaid
flowchart TD
  MA["MainActivity.kt"] --> PF["PlayerFragment.kt"]
  MA --> VM["MainViewModel.kt"]
  VM --> TVM["TVListModel.kt"]
  VM --> HC["HttpClient.kt"]
  VM --> EPG["EPGXmlParser.kt"]
  MA --> SF["SettingFragment.kt"]
  SF --> SRV["SimpleServer.kt"]
```

## Trying it
```shell
adb install my-tv-0.apk
```

## Cost and gotchas
You have to supply the sources; automatic update may overwrite saved text.
The configuration server listens on port 34567. Channel numbers limited to 3 digits.

## What it is not
Not a content provider; the legality of the streams you add is your responsibility.
Catch-up playback is only on the to-do list.

## Alternatives
None named in the README.

## For you
A consumer player unrelated to your trade.
