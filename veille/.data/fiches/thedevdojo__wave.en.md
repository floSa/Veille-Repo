# thedevdojo/wave

> **SaaS foundation on Laravel** with accounts, subscriptions and administration already in place.

## The problem
Every SaaS rebuilds authentication, billing, roles and an admin interface from scratch.

## What it actually does
Provides profiles, subscriptions, roles, notifications, blog, API, themes and extensions.
Billing through Stripe or Paddle.
Administration of users and plans with Filament.
Front end supplied by the `anchor` theme.

## How it is wired
```mermaid
flowchart TD
  ROUTE["routes/web.php"] --> THEME["themes/anchor"]
  PROV["AppServiceProvider.php"] --> WSP["WaveServiceProvider.php"]
  WSP --> WAVE["Wave.php"]
  WSP --> PLUG["PluginManager.php"]
  STR["Stripe.php"] --> WAVE
  ADM["AdminPanelProvider.php"] --> USR["UserResource.php"]
```

## Trying it
No command documented in the README: automatic installer or manual installation, described in the documentation.

## Cost and gotchas
Free (MIT). Actual requirement: PHP and Laravel. Stripe or Paddle take their fees.

## What it is not
It is not a turnkey SaaS: the product remains to be written.
The README details neither prerequisites nor installation.

## Alternatives
None named in the README.

## For you
Skip it: a PHP stack, a poor fit for a Python profile serving models.
