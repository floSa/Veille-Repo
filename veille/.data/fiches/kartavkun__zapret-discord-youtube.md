---
schema: 1
depot: kartavkun/zapret-discord-youtube
source_readme_sha: e3ce23afc782b37c
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# kartavkun/zapret-discord-youtube

> **Scripts d'installation** de zapret sous Linux pour rétablir Discord et YouTube bloqués.

## Le problème
Des fournisseurs d'accès filtrent certains services par inspection de paquets, et configurer zapret à la main est ardu.

## Ce que ça fait vraiment
Un script détecte la distribution, installe zapret et propose des configurations toutes prêtes avec listes de domaines et d'adresses. Des menus ajoutent des domaines, testent les stratégies et reviennent en arrière. Module NixOS fourni.

## Comment c'est branché
```mermaid
flowchart TD
  SU["setup.sh"] --> IN["install.sh"]
  IN --> CB["configs/config.base"]
  CB --> GE["configs/general"]
  GE --> LG["list-general.txt"]
  GE --> IP["ipset-all.txt"]
  UZ["utils-zapret.sh"] --> TS["test-zapret.lua"]
  NX["nixos/module.nix"] --> CB
```

## Essayer
```bash
bash <(curl -s https://raw.githubusercontent.com/kartavkun/zapret-discord-youtube/main/setup.sh)
```

## Coût et pièges
Gratuit. Le script s'exécute depuis Internet avec droits root : le lire avant. Les stratégies cessent de fonctionner quand le filtrage évolue. Légalité variable selon le pays.

## Ce que ce n'est pas
Ni un VPN ni un outil d'anonymat : il modifie la forme du trafic. Il ne traite pas Windows.

## Alternatives
- bol-van/zapret : l'outil d'origine, pour les questions Linux.
- Flowseal : la version Windows.

## Pour toi
À ignorer hors réseau censuré : utile à un particulier concerné, pas à un projet data.

