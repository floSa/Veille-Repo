---
schema: 1
depot: openshift/openshift-docs
source_readme_sha: be1bc42cb8e9bfec
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# openshift/openshift-docs

> **Sources AsciiDoc de la documentation** OpenShift et OKD, tenues par les équipes de Red Hat.

## Le problème
Documenter plusieurs produits et versions à partir d'un même contenu devient vite ingérable à la main.

## Ce que ça fait vraiment
Des fichiers AsciiDoc et des cartes de sujets décrivent le contenu par produit, distribution et version.
Des scripts assemblent les livres et les convertissent avec Asciidoctor et un convertisseur HTML maison.
Le README annonce la migration vers une autre plateforme : les contributions externes passent par des tickets.

## Comment c'est branché
```mermaid
flowchart TD
  TM["_topic_map.yml"] --> PA["build_for_portal.py"]
  TOP["sujets index.adoc"] --> PA
  PA --> AD["Asciidoctor"]
  BP["build.py"] --> AD
  CC["custom-html5-converter.rb"] --> AD
  CC --> PUB["portail de documentation"]
  PUB --> SR["hc-search.js"]
```

## Essayer
Aucune commande documentée dans le README. La documentation se lit sur docs.redhat.com.

## Coût et pièges
Gratuit, Apache-2.0. Les auteurs internes utilisent désormais Adobe Experience Manager.
Ce dépôt peut donc ne plus être la source de référence.

## Ce que ce n'est pas
Ce n'est pas le code d'OpenShift.
Ce n'est pas un générateur de documentation réutilisable tel quel.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu exploites OpenShift, et dans ce cas le portail publié est plus lisible que les sources.

