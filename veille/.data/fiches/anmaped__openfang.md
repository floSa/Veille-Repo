---
schema: 1
depot: anmaped/openfang
source_readme_sha: d0d11079c8399d38
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [Docker]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, dernier commit ancien]
verdict: ignorer
---

# anmaped/openfang

> **Micrologiciel alternatif pour caméras à puce Ingenic T20, pour bricoleurs.**

## Le problème
Ces caméras bon marché dépendent du micrologiciel et du cloud du fabricant.

## Ce que ça fait vraiment
Construit avec Buildroot un noyau, un U-Boot et un système de fichiers corrigés.
Au démarrage, lance un serveur web lighttpd, des CGI et la détection de mouvement.
Inclut un serveur RTSP.

## Comment c'est branché
```mermaid
flowchart TD
  dk["Dockerfile"] --> bs["buildopenfang.sh"]
  bs --> bc["buildroot.config"]
  bc --> kc["kernel.config"]
  bs --> ri["fs/etc/init.d/rcS"]
  ri --> lt["lighttpd.conf"]
  lt --> cg["cgi-bin/api.cgi"]
```

## Essayer
Aucune commande dans le README ; il renvoie aux guides d'installation et de compilation Docker.

## Coût et pièges
Matériel T20 requis ; flasher peut rendre la caméra inutilisable.
Dernier push en juin 2022.

## Ce que ce n'est pas
Pas compatible T10 à ce stade, ni avec l'ancienne XiaoFang ARM.
Pas maintenu récemment.

## Alternatives
- EliasKotlyar/Xiaomi-Dafang-Hacks : recommandé pour les caméras T10.
- samtap/fang-hacks : pour la XiaoFang classique à processeur ARM.

## Pour toi
À ignorer : firmware ancien pour un matériel précis ; un flux RTSP s'obtient autrement pour de la vision.

