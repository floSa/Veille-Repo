---
schema: 1
depot: DaoCloud/public-image-mirror
source_readme_sha: 43fdaca51d56e0f3
ecrite_le: 2026-12-22
nature: service
deploiement: SaaS
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# DaoCloud/public-image-mirror

> **Miroir d'images de conteneurs** pour accélérer les téléchargements depuis la Chine.

## Le problème
Les registres comme `gcr.io` sont lents à joindre depuis la Chine.

## Ce que ça fait vraiment
On préfixe le nom de l'image par `m.daocloud.io/` pour passer par le miroir.
Les empreintes sha256 restent celles de la source ; le cache dure 30 jours.
Une liste blanche règle les images admises ; le code serveur est ailleurs.

## Comment c'est branché
```mermaid
flowchart TD
  USER["Utilisateur"] --> MIR["Service miroir"]
  MIR --> UP["Registre amont"]
  MIR --> CACHE["Cache d'images"]
  WF["update-allows-list.yml"] --> AL["allows.txt"]
  SK["SKILL.md"] --> AL
  USER --> LOC["docs/local-cache"]
```

## Essayer
```bash
docker run -d -P m.daocloud.io/docker.io/library/nginx
```

## Coût et pièges
Liste blanche et limitation de débit, saturation aux heures de pointe en Chine.
Les tags comme `latest` peuvent servir une version ancienne.

## Ce que ce n'est pas
Pas un registre où pousser ses images.
Pas utile hors de Chine a priori.

## Alternatives
- wzshiming/repimage : webhook Kubernetes qui réécrit les images, en complément plutôt qu'à la place.

## Pour toi
Ignorer : hors de Chine, il ajoute un intermédiaire sans bénéfice pour tes chaînes de déploiement.

