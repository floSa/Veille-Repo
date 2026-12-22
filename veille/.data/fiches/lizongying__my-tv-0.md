---
schema: 1
depot: lizongying/my-tv-0
source_readme_sha: efcfb0678fa0f392
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dernier commit ancien, mainteneur unique]
verdict: ignorer
---

# lizongying/my-tv-0

> **Lecteur de télévision Android** à sources vidéo configurables, pour téléviseurs et téléphones.

## Le problème
Il faut un lecteur pilotable à la télécommande pour ses propres listes de chaînes.

## Ce que ça fait vraiment
Lit des listes au format txt, m3u ou json, locales ou distantes.
`MainActivity` assemble lecture, liste de chaînes et réglages ; un serveur intégré permet la configuration à distance par QR code.
Gère favoris, guide des programmes et proxy.

## Comment c'est branché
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

## Essayer
```shell
adb install my-tv-0.apk
```

## Coût et pièges
Les sources sont à fournir ; la mise à jour automatique peut écraser le texte sauvegardé.
Le serveur de configuration écoute sur le port 34567. Numéros de chaîne limités à 3 chiffres.

## Ce que ce n'est pas
Pas un fournisseur de contenus ; la légalité des flux ajoutés reste à ta charge.
La relecture différée n'est qu'en liste de tâches.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Lecteur grand public sans lien avec ton métier.

