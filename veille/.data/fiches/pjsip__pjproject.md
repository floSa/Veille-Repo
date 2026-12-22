---
schema: 1
depot: pjsip/pjproject
source_readme_sha: b4b2034306971b7d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: surveiller
---

# pjsip/pjproject

> **Bibliothèque C** de communication audio et vidéo sur SIP, pour développeurs de téléphonie.

## Le problème
Implémenter SIP, RTP et la traversée de NAT soi-même est long et délicat.

## Ce que ça fait vraiment
Implémente SIP, SDP, RTP, STUN, TURN et ICE.
API de haut niveau en C, C++, Java, C# et Python.
Fonctionne du poste de bureau à l'embarqué et au mobile.

## Comment c'est branché
```mermaid
flowchart TD
  PL["pjlib"] --> UT["pjlib-util"]
  UT --> NAT["pjnath"]
  UT --> SIP["pjsip"]
  NAT --> MED["pjmedia"]
  TP["third_party codecs"] --> MED
  SIP --> APP["pjsip-apps"]
  MED --> APP
```

## Essayer
Aucune commande dans le README, qui renvoie à docs.pjsip.org pour la compilation par plateforme.

## Coût et pièges
Gratuit sous GPL-2.0 : vérifier la compatibilité avant de l'intégrer à un produit fermé. Compilation native à prévoir.

## Ce que ce n'est pas
Ce n'est pas un serveur téléphonique prêt à l'emploi ni un moteur de reconnaissance vocale.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller si tu dois brancher un agent vocal sur la téléphonie SIP, grâce à son API Python.

