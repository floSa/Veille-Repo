---
schema: 1
depot: AsamK/signal-cli
source_readme_sha: f0cb4f8450913532
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# AsamK/signal-cli

> **Ligne de commande** pour Signal, destinée aux serveurs qui envoient des alertes.

## Le problème
Signal n'a pas d'interface officielle pour qu'un serveur envoie ou reçoive des messages.

## Ce que ça fait vraiment
Enregistre ou lie un compte, envoie et reçoit des messages.
Un mode démon expose une interface JSON-RPC ou D-Bus.
S'appuie sur un libsignal-service-java modifié tiré de Signal-Android.
Un client d'exemple en Rust est fourni.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["Main.java"] --> CMD["commands"]
  CMD --> MAN["lib manager"]
  RPC["jsonrpc"] --> MAN
  DBUS["dbus"] --> MAN
  RUST["client Rust"] --> RPC
  MAN --> NAT["libsignal natif"]
```

## Essayer
```bash
signal-cli link
signal-cli -a ACCOUNT send -m "This is a message" RECIPIENT
signal-cli -a ACCOUNT receive
```

## Coût et pièges
Java 25 ou plus pour la version JVM, et un numéro de téléphone pour s'enregistrer, qui désinscrit l'autre client. Il faut recevoir régulièrement, et les versions de plus de trois mois peuvent cesser de fonctionner.

## Ce que ce n'est pas
Ce n'est pas un client officiel de Signal. Ce n'est pas un outil d'envoi en masse.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Utile pour recevoir sur ton téléphone l'alerte d'un entraînement ou d'un pipeline, à condition d'accepter la mise à jour fréquente.

