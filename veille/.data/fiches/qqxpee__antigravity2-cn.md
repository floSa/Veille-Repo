---
schema: 1
depot: qqxpee/antigravity2-cn
source_readme_sha: 8a041bc82fb5a6a5
ecrite_le: 2026-12-19
nature: extension
deploiement: autre
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# qqxpee/antigravity2-cn

> Pack de traduction en chinois simplifié et traditionnel pour le client Antigravity, par injection dans l'application.

## Le problème
Le client Antigravity n'existe qu'en anglais, ce qui gêne les utilisateurs sinophones.

## Ce que ça fait vraiment
Un script d'installation appelle `localization_engine.js`, qui ouvre `app.asar`, y injecte des correctifs du processus principal et du preload, puis charge des dictionnaires JSON à l'affichage. Bascule entre chinois simplifié, traditionnel et anglais sans redémarrage. Mise à jour manuelle par défaut, avec sauvegarde et retour arrière.

## Comment c'est branché
```mermaid
flowchart TD
  I["install_win.bat / install_mac.command / install_linux.sh"] --> E["localization_engine.js"]
  E --> A["src/asar_patcher.js"]
  A --> M["src/main_patches.js"]
  A --> P["src/preload_runtime.js"]
  D["dicts/ et dicts_tw/"] --> P
  R["scripts/ensure_localized.js"] --> E
```

## Essayer
```bash
git clone https://github.com/qqxpee/antigravity2-cn.git
./install_linux.sh
node localization_engine.js --huifu   # désinstaller et restaurer l'anglais
```

## Coût et pièges
Gratuit, mais modifie le fichier `app.asar` d'une application tierce (sauvegarde `app.asar.bak` créée). Node.js requis. Une mise à jour officielle peut annuler la traduction. Option Windows : copie d'un `.dll` de proxy tiers dans l'installation.

## Ce que ce n'est pas
Pas une traduction officielle ni un outil du client Antigravity lui-même. Documentation presque entièrement en chinois.

## Alternatives
Dictionnaire d'origine cité : yiheng8023/antigravity-chinese. Proxy Windows cité : yuaotian/antigravity-proxy.

## Pour toi
À ignorer : utile seulement si tu utilises Antigravity en chinois, et il touche aux binaires d'une application tierce.

