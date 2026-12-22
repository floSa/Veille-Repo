# cv-cat/DouYin_Spider

> Python collector of Douyin data (videos, comments, live) for analysis or automation.

## The problem
Douyin does not offer, here, simple access to its public and live data.
The site's requests have to be reproduced by hand.

## What it actually does
Retrieves profiles, works, comments, searches and follower lists, then exports to JSON, Excel or media.
Listens to live rooms and private messages over WebSocket, decoded with protobuf.
Rebuilds the request signatures in Python, and can also publish, comment and send messages.

## How it is wired
```mermaid
flowchart TD
  MAIN["main.py"] --> DAPI["douyin_api.py"]
  DAPI --> HDR["builder/header.py"]
  HDR --> XB["xbogus_pure.py"]
  QP["quick_publish.py"] --> CAPI["douyin_creator_api.py"]
  SRV["dy_live/server.py"] --> PB["live.proto"]
```

## Trying it
```bash
pip install -r requirements.txt
python main.py
python dy_live/server.py
```

## Cost and gotchas
Python 3.9 or later, Node.js optional, and the full cookie of a logged-in account in `.env`.
Bypassing the site's controls exposes you to account blocking and probably breaches its terms of use.

## What it is not
Not an official API: any change to the site can break it.
No licence declared, and collecting personal data is your responsibility.

## Alternatives
No alternative named in the README.

## For you
Skip: a fragile data source, with no licence and legally exposed for professional use.
