---
schema: 1
depot: deskflow/deskflow
source_readme_sha: 029e6d287af66115
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: adopter
---

# deskflow/deskflow

> **Partage** d'un clavier et d'une souris entre plusieurs ordinateurs, pour utilisateurs multiposte.

## Le problème
Deux ou trois machines sur un bureau imposent autant de claviers, ou un boîtier KVM matériel.

## Ce que ça fait vraiment
Un serveur capte le clavier et la souris du poste principal, les clients les rejouent.
Le presse-papiers est partagé, le chiffrement TLS est actif par défaut et Wayland est pris en charge.
Compatible avec Input Leap, Barrier et Synergy 1.
Une interface Qt pilote un processus cœur et un service d'arrière-plan.

## Comment c'est branché
```mermaid
flowchart TD
  G["deskflow-gui"] --> I["CoreIpcServer.cpp"]
  I --> A["App.cpp"]
  A --> S["Server.cpp"]
  A --> C["Client.cpp"]
  S --> T["Transport TCP TLS"]
  C --> T
  C --> P["Plateforme d'entrée"]
```

## Essayer
```bash
brew tap deskflow/tap
brew install deskflow
xattr -c /Applications/Deskflow.app
```
Sur les autres systèmes : paquets des Releases, dépôt de paquets ou compilation (voir wiki).

## Coût et pièges
Gratuit. Sur macOS, autoriser l'accessibilité ; les applications ne sont pas notariées.
Linux exige libei 1.3, libportal 0.8 et Qt 6.7, sinon passer par flatpak.

## Ce que ce n'est pas
Pas un KVM complet : aucune vidéo n'est transmise.
Synergy 3 n'est pas encore compatible.

## Alternatives
- Lan Mouse : implémentation en Rust avec interfaces natives.
- Synergy : fork commercial aval qui finance Deskflow.
- Input Leap : dérivé inactif, à éviter.

## Pour toi
Utile si tu jongles entre un portable et une station GPU sous Linux : un seul clavier, sans matériel.

