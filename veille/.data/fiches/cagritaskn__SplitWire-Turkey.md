---
schema: 1
depot: cagritaskn/SplitWire-Turkey
source_readme_sha: 221ad97d77cd4a90
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# cagritaskn/SplitWire-Turkey

> **Application Windows** qui automatise le contournement du filtrage DPI pour les internautes en Turquie.

## Le problème
Des services comme Discord sont restreints par inspection de paquets chez les fournisseurs turcs.
Installer et régler à la main les outils de contournement est fastidieux.

## Ce que ça fait vraiment
Depuis une seule interface, elle installe en services WireSock, ByeDPI, Zapret, Zapret2 ou GoodbyeDPI.
Elle règle le DNS chiffré pour tout le système et propose des outils de réparation de Discord.
La désinstallation annonce le retour aux réglages d'origine.

## Comment c'est branché
```mermaid
flowchart TD
  BLD["src/build_simple.bat"] --> SWT["src/SplitWireTurkey"]
  SWT --> LANG["LanguageManager.cs"]
  SWT --> PRE["src/Prerequisites"]
  SWT --> WS["deploy/wiresock exe"]
  ISS["SplitWire-Turkey-Setup.iss"] --> PRE
  ISS --> WS
```

## Essayer
Aucune commande documentée : on télécharge l'installeur depuis les releases.

## Coût et pièges
Windows uniquement ; droits système, services installés et DNS modifié.
Binaire non signé (alerte SmartScreen) et Kaspersky bloque WinDivert. La légalité du contournement dépend du pays.

## Ce que ce n'est pas
Ce n'est pas un VPN d'anonymat : le but est de lever des restrictions d'accès.
Certaines méthodes peuvent casser d'autres sites ou applications.

## Alternatives
- a-mertdincer/SplitWire-Turkey-macOS : pour macOS.
- SplitCord-Turkey : projet du même auteur, en cas de problèmes avec le client Discord.

## Pour toi
À ignorer : outil très local, qui modifie le réseau de la machine et n'a aucun usage data.

