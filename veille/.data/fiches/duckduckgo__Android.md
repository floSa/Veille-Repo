---
schema: 1
depot: duckduckgo/Android
source_readme_sha: 0540caf3d1b6e87a
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# duckduckgo/Android

> **Code du navigateur Android** DuckDuckGo et de ses protections de vie privée.

## Le problème
Les navigateurs et applications mobiles laissent les traqueurs suivre l'utilisateur.

## Ce que ça fait vraiment
Navigateur avec stockage web géré, protection contre le suivi par VPN local, accès à Duck.ai, balayage de suppression de données personnelles et fonctions d'abonnement.

## Comment c'est branché
```mermaid
flowchart TD
  U["utilisateur"] --> W["sessions WebView"]
  UI["contrôles d'applications"] --> VM["état de protection"]
  H["pont JS Duck.ai"] --> ST["stockage Duck.ai"]
  PS["service de scan PIR"] --> PJ["exécuteur PIR"]
  C["API du contrôleur VPN"] --> SV["contrôleur VPN"]
```

## Essayer
```bash
git clone --recursive https://github.com/duckduckgo/android.git
git submodule update --init
```

## Coût et pièges
Sous-modules obligatoires et chaîne Android nécessaire pour compiler (non détaillée). Certaines fonctions relèvent d'un abonnement.

## Ce que ce n'est pas
Pas une bibliothèque réutilisable clé en main. Le schéma ne montre qu'une partie des sous-systèmes.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer comme outil de travail : intéressant seulement pour étudier une grande application Kotlin modulaire.

