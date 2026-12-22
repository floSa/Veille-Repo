# teesofttech/SMSBridge

> **.NET SDK** unifying SMS sending across several providers, for application developers.

## The problem
Each SMS provider has its own API and errors; switching means rewriting code.

## What it actually does
An `ISmsClient` interface, more than sixty providers according to the architecture, switching through configuration.
Fails over to a backup provider only if the failure is transient and the message was not accepted.
Verifies and parses status callbacks; logs neither bodies nor numbers.

## How it is wired
```mermaid
flowchart TD
  a["ISmsClient.cs"] --> c["SmsClient.cs"]
  c --> d["SmsMessageValidator.cs"]
  c --> e["FailoverSmsProviderRouter.cs"]
  e --> b["ISmsProvider.cs"]
  b --> g["TwilioSmsProvider.cs"]
  b --> h["VonageSmsProvider.cs"]
  k["TwilioWebhookVerifier.cs"] --> j["TwilioWebhookParser.cs"]
```

## Trying it
```bash
dotnet new web -n SmsBridgeExample -f net10.0
cd SmsBridgeExample
dotnet add package SmsBridge
dotnet user-secrets init
dotnet run -- --urls http://localhost:5157
```

## Cost and gotchas
.NET 10 minimum; each SMS is billed by the provider. Protect any sending endpoint against abuse.
A success means accepted, not received; `Parse` alone does not verify the sender.

## What it is not
Neither a messaging platform nor an SMS provider.
Failover does not apply to providers forced per message.

## Alternatives
None named as a competitor in the README.

## For you
Watch: the handling of ambiguous failures is a good design model, but you only have a use for it in .NET.
