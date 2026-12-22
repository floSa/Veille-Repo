---
schema: 1
depot: teesofttech/SMSBridge
source_readme_sha: f9413bab890a962f
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [clé d'API, compte à créer, service tiers]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# teesofttech/SMSBridge

> **SDK .NET** unifiant l'envoi de SMS chez plusieurs fournisseurs, pour développeurs d'applications.

## Le problème
Chaque fournisseur SMS a son API et ses erreurs ; en changer oblige à réécrire du code.

## Ce que ça fait vraiment
Une interface `ISmsClient`, plus de soixante fournisseurs selon l'architecture, changement par configuration.
Bascule vers un fournisseur de secours seulement si l'échec est transitoire et le message non accepté.
Vérifie et analyse les callbacks de statut ; ne journalise ni corps ni numéros.

## Comment c'est branché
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

## Essayer
```bash
dotnet new web -n SmsBridgeExample -f net10.0
cd SmsBridgeExample
dotnet add package SmsBridge
dotnet user-secrets init
dotnet run -- --urls http://localhost:5157
```

## Coût et pièges
.NET 10 minimum ; chaque SMS est facturé par le fournisseur. Protéger tout endpoint d'envoi contre les abus.
Un succès signifie accepté, pas reçu ; `Parse` seul ne vérifie pas l'expéditeur.

## Ce que ce n'est pas
Pas une plateforme de messagerie ni un fournisseur SMS.
La bascule ne s'applique pas aux fournisseurs forcés par message.

## Alternatives
Aucune nommée comme concurrente dans le README.

## Pour toi
Surveiller : la gestion des échecs ambigus est un bon modèle de conception, mais tu n'en as l'usage qu'en .NET.

