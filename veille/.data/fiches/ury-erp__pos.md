---
schema: 1
depot: ury-erp/pos
source_readme_sha: 851a6b3f5f260580
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# ury-erp/pos

> **Caisse web** de restaurant sur ERPNext et Frappe : tables, menus, commandes, encaissement.

## Le problème
Un restaurant a besoin de prendre commandes et encaissements au comptoir et en salle.

## Ce que ça fait vraiment
Interface Vue compilée par Vite, servie par Frappe.
Ouverture et clôture de caisse, choix de table et menu, commande sur place, livraison ou à emporter.
Impression des tickets avec QZ.

## Comment c'est branché
```mermaid
flowchart TD
  HK["ury_pos/hooks.py"] --> UH["www/urypos.html"]
  VC["vite.config.js"] --> UH
  MJ["main.js"] --> AV["App.vue"]
  AV --> RT["router/index.js"]
  RT --> CT["Cart.vue"]
  CT --> FS["frappeSdk.js"]
  CT --> PQ["PrintWithQz.js"]
```

## Essayer
Aucune commande dans le README ; il renvoie au guide d'installation, URY d'abord.

## Coût et pièges
Il faut installer ERPNext et URY. Dépôt non maintenu : le code a déménagé vers URY.

## Ce que ce n'est pas
Ce n'est plus la version active.
Aucune compatibilité ascendante n'est garantie.

## Alternatives
- URY : nouvel emplacement annoncé du projet.

## Pour toi
Ignorer : caisse de restaurant et dépôt abandonné au profit d'URY.

