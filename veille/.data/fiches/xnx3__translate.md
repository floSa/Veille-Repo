---
schema: 1
depot: xnx3/translate
source_readme_sha: 2e2ee859de03006c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: rien à installer
prerequis: [service tiers]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dépend d'un SaaS]
verdict: surveiller
---

# xnx3/translate

> Script JavaScript qui traduit automatiquement une page web, pour éditeurs de sites.

## Le problème
Internationaliser un site impose des fichiers de langue et des modifications de chaque page.

## Ce que ça fait vraiment
Quelques lignes de script analysent le DOM et traduisent les textes, y compris ceux ajoutés dynamiquement.
Un cache local et des règles d'exclusion ou de terminologie règlent le résultat.
Le service de traduction peut être auto-hébergé, avec des modèles de langue.

## Comment c'est branché
```mermaid
flowchart TD
  demo["demo.html"] --> tj["translate.js"]
  tj --> core["translate.core"]
  core --> adm["translate.service-admin"]
  dep["deploy/service.sh"] --> core
  tst["tests/scenarios/"] --> tj
```

## Essayer
Aucune commande shell : ajouter le script à la page puis appeler
```javascript
translate.language.setLocal('chinese_simplified');
translate.service.use('client.edge');
translate.execute();
```

## Coût et pièges
MIT ; par défaut les textes partent vers des services de traduction externes. Une offre d'entreprise est réservée à certains utilisateurs.

## Ce que ce n'est pas
Pas un remplacement d'une localisation relue.
Le modèle translate100 est décrit par l'auteur comme de qualité moyenne.

## Alternatives
Aucune concurrente nommée dans le README.

## Pour toi
À surveiller pour traduire vite une interface interne ; vérifie d'abord où partent les textes, ou auto-héberge le service.

