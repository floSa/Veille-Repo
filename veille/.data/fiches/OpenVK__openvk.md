---
schema: 1
depot: OpenVK/openvk
source_readme_sha: e958cef81489e388
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# OpenVK/openvk

> CMS de réseau social imitant l'ancien VKontakte, à héberger soi-même.

## Le problème
Recréer un réseau social de style ancien, hors d'une plateforme propriétaire, demande un logiciel complet.

## Ce que ça fait vraiment
Application PHP avec presenters et modèles sur une base MySQL.
Expose une API compatible VK et une API de service.
`openvkctl` gère les migrations ; Redis apporte les notifications en temps réel.

## Comment c'est branché
```mermaid
flowchart TD
  HT["htdocs/index.php"] --> ROUTES["Web/routes.yml"]
  ROUTES --> PRES["Web/Presenters"]
  PRES --> MOD["Web/Models"]
  VKAPI["VKAPI/Handlers"] --> MOD
  CLI["openvkctl"] --> INST["install/sqls"]
  MOD --> INST
```

## Essayer
```bash
git clone https://github.com/openvk/openvk /opt/openvk
cd /opt/openvk && composer install
./openvkctl upgrade
```

## Coût et pièges
PHP 8.4, MySQL ou MariaDB, 2 Go de RAM minimum. Le compte administrateur par défaut a le mot de passe `admin` : à changer immédiatement.

## Ce que ce n'est pas
Ce n'est ni un produit VK ni une version stable : le README dit le code non stabilisé.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : réseau social PHP de nostalgie, sans lien avec tes sujets.

