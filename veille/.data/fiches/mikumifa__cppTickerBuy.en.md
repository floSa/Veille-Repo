# mikumifa/cppTickerBuy

> **Purchase assistant** for Allcpp tickets with a Gradio interface, for visitors of Chinese conventions.

## The problem
High-demand tickets sell out in seconds, too fast for manual purchase.

## What it actually does
Retrieves events, tickets and buyers, then generates a configuration.
Launches timed or repeated purchase attempts, with NTP clock synchronization.
Displays orders and their payment QR code, and notifies through PushPlus or Server酱.

## How it is wired
```mermaid
flowchart TD
  App["main.py"] --> Set["tab/settings.py"]
  App --> Go["tab/go.py"]
  Set --> Req["CppRequest.py"]
  Req --> Ck["CookieManager.py"]
  Ck --> KV["KVDatabase.py"]
  Go --> Clk["TimeService.py"]
```

## Trying it
No install command in the README. On Windows you download `cppTickerBuy.zip`. From source, `main.py` accepts the option:
```bash
--share
```

## Cost and gotchas
Requires an Allcpp account. Automated purchasing may violate the platform's terms and get the account blocked. The project is archived.

## What it is not
Neither a guaranteed ticket nor a resale tool: the README forbids profiting from it. The user manual is not written.

## Alternatives
- Koileo/ticket_for_allcpp: lets you launch several tickets at the same time.

## For you
Ignore: archived ticketing bot, with no data value and legally fragile.
