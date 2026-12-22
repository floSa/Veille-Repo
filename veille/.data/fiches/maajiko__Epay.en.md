# maajiko/Epay

> A **PHP platform** aggregating Chinese payment methods for developers and merchants.

## The problem
Integrating Alipay, WeChat, QQ and other channels means as many integrations.
Tracking orders and settlements becomes cumbersome.

## What it actually does
Entry pages create an order, run a risk check, then delegate to a channel plugin.
The admin area handles statistics, payouts and revenue sharing.
RSA signing, a blacklist and two-factor authentication are provided.

## How it is wired
```mermaid
flowchart TD
  S["submit.php"] --> C["common.php"]
  A["api.php"] --> C
  C --> P["Payment.php"]
  P --> R["RiskCheck.php"]
  P --> PL["plugins"]
  AD["admin"] --> P
```

## Trying it
No command documented in the README.

## Cost and gotchas
Merchant accounts required; no licence declared despite the "open source" claim.
"Contract-free payment" may break providers' rules.

## What it is not
It is not a licensed payment provider.
The advertised security is not demonstrated by the README.

## Alternatives
- v03413/bepusdt: a plugin for collecting payments in USDT, a complement rather than an alternative.

## For you
Skip it: sensitive payments, no licence and outside the data field.
