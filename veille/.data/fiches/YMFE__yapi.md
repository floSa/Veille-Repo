---
schema: 1
depot: YMFE/yapi
source_readme_sha: d51f4e7d2aab9f01
ecrite_le: 2026-12-22
nature: service
deploiement: npm
prerequis: [Node, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [dernier commit ancien]
verdict: ignorer
---

# YMFE/yapi

> **Plateforme de gestion d'API** auto-hébergée avec mocks et tests, pour équipes de développement.

## Le problème
Les contrats d'API circulent dans des documents périmés.
Le front attend que le back soit prêt.

## Ce que ça fait vraiment
Définit les réponses avec Json5 et Mockjs, gère les droits par projet.
Débogue les requêtes comme Postman, lance des tests avec assertions et sert des mocks.
Importe Postman, HAR et Swagger ; des plugins ajoutent mock avancé et wiki.

## Comment c'est branché
```mermaid
flowchart TD
  CI["client/containers"] --> RO["server/router.js"]
  AP["server/app.js"] --> RO
  RO --> CN["server/controllers"]
  CN --> MO["server/models"]
  AP --> MS["mockServer.js"]
  PX["exts plugins"] --> CN
```

## Essayer
```bash
npm install -g yapi-cli --registry https://registry.npm.taobao.org
yapi server
```

## Coût et pièges
Node 7.6+ et MongoDB 2.6+. Le mot de passe par défaut `ymfe.org` doit être changé.
Le registre npm indiqué est ancien et le dernier push date d'août 2024.

## Ce que ce n'est pas
Pas une passerelle d'API : il documente et simule, il ne route pas le trafic de production.
Documentation en chinois, et 1 625 issues ouvertes.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : projet peu actif et dépendances anciennes, risqué pour un nouveau déploiement.

