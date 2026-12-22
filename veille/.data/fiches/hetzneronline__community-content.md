---
schema: 1
depot: hetzneronline/community-content
source_readme_sha: a161b3ece8713529
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [matière insuffisante]
verdict: surveiller
---

# hetzneronline/community-content

> **Tutoriels communautaires** de Hetzner sur l'administration de serveurs, en plusieurs langues.

## Le problème
Installer un VPN, un cluster ou un service sur un serveur loué demande des pas-à-pas fiables.

## Ce que ça fait vraiment
Regroupe des tutoriels Markdown par sujet, avec versions anglaise ou allemande, certains accompagnés de scripts ou de fichiers Terraform.
Les contributions passent par pull request et relecture.

## Comment c'est branché
```mermaid
flowchart TD
  CT["contributing.md"] --> TPL["tutorial-template.md"]
  TPL --> TUT["tutorials/"]
  LINT[".markdownlint.jsonc"] --> TUT
  TUT --> K8S["install-kubernetes-cluster"]
  TUT --> AI["ai-chatbot-with-ollama-and-open-webui"]
  K8S --> TF["howto-hcloud-terraform"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit à lire ; les exemples supposent souvent un serveur payant chez Hetzner. Relectures lentes faute de gestionnaires.

## Ce que ce n'est pas
Pas une documentation officielle de produit garantie à jour.
Qualité variable selon les auteurs.

## Alternatives
- Aucune citée dans le README.

## Pour toi
À surveiller : utile comme réserve de recettes pour héberger soi-même un modèle ou un cluster à bas coût.

