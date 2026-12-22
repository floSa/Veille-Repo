---
schema: 1
depot: mullvad/mullvad-browser
source_readme_sha: 01f50e6177cb5de0
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: surveiller
---

# mullvad/mullvad-browser

> **Navigateur anti-pistage** issu de Mullvad et du Tor Project, à utiliser avec un VPN.

## Le problème
Les navigateurs ordinaires se laissent suivre par empreinte et traceurs.
Le navigateur Tor protège, mais impose le réseau Tor.

## Ce que ça fait vraiment
Un navigateur de type Tor Browser sans le réseau Tor, conçu pour réduire pistage et empreinte.
Disponible sur Linux 64 bits, Windows 10+ et macOS 14+.
La branche `main` ne contient qu'un README et des scripts de publication ; le code vit dans les branches, tags et chez le Tor Project.

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md"] --> B["Branches et tags : code source"]
  R --> G["Tor Project GitLab"]
  B --> S1["scripts/create_draft_release.sh"]
  S1 --> S2["scripts/trigger_slack_webhook.sh"]
```

## Essayer
Aucune commande documentée : télécharger depuis la page officielle et vérifier la signature ; paquets `.deb` et `.rpm` via les dépôts Mullvad.

## Coût et pièges
Navigateur gratuit ; un VPN de confiance est conseillé et se paie à part.
Aucune licence déclarée sur la branche affichée.

## Ce que ce n'est pas
Ce n'est pas un VPN ni le navigateur Tor : il ne masque pas l'adresse IP à lui seul.
Ce dépôt n'est pas le bon endroit pour lire le code.

## Alternatives
Tor Browser, si l'anonymat réseau est requis (cité dans le README).

## Pour toi
À surveiller pour la navigation privée personnelle ; aucun rôle dans un travail data ou IA.

