---
schema: 1
depot: TheHostingTool/TheHostingTool
source_readme_sha: 5ac855abac8f74a6
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier, dernier commit ancien]
verdict: ignorer
---

# TheHostingTool/TheHostingTool

> **Script PHP de gestion de clients** pour hébergeurs web gratuits.

## Le problème
Gérer à la main inscriptions, comptes, factures et support d'un hébergement gratuit prend vite tout le temps.

## Ce que ça fait vraiment
Panneau PHP avec espaces admin, client, commande et support. Il gère la base, les factures, les serveurs (modules whm ou da), les types de comptes et PayPal. Le rendu passe par des templates et des thèmes.

## Comment c'est branché
```mermaid
flowchart TD
  ADM["admin/index.php"] --> MAIN["class_main.php"]
  ORD["order/index.php"] --> MAIN
  MAIN --> DB["class_db.php"]
  MAIN --> INV["class_invoice.php"]
  MAIN --> SRV["class_server.php"]
  SRV --> WHM["servers/whm.php"]
  INV --> PP["paypal.class.php"]
```

## Essayer
Aucune commande documentée : visiter `/install` sur le serveur et suivre le guide du wiki.

## Coût et pièges
Gratuit, mais code PHP sans push depuis 2020 : vérifier la compatibilité PHP et la sécurité avant toute exposition. Les mises à niveau se font version par version.

## Ce que ce n'est pas
Ce n'est pas un hébergeur ni un panneau de serveur complet : il s'appuie sur des serveurs existants. Le README annonce la GPLv3, non reconnue par GitHub.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : projet abandonné de fait, exposant paiements et comptes clients, sans lien avec un profil data.

