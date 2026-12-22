---
schema: 1
depot: sabamdarif/termux-desktop
source_readme_sha: 296ba15410bbff2b
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# sabamdarif/termux-desktop

> Script installant un bureau Linux graphique dans Termux sur Android.

## Le problème
Obtenir une interface graphique accélérée dans Termux demande de nombreux réglages manuels.

## Ce que ça fait vraiment
Installe Xfce, LXQt ou Openbox avec thèmes et pilotes d'accélération (Adreno, Mali).
Affiche via Termux:X11 ou VNC.
Propose un magasin d'applications, un conteneur proot/chroot et la réutilisation d'un fichier de configuration.

## Comment c'est branché
```mermaid
flowchart TD
  ST["setup-termux-desktop"] --> GEN["generic.conf"]
  GEN --> HWA["enable-hw-acceleration"]
  HWA --> ADR["adreno.conf"]
  HWA --> MAL["mali.conf"]
  ST --> DC["distro-container-setup"]
  ST --> AM["add2menu.py"]
```

## Essayer
```bash
bash <(curl -Lf https://raw.githubusercontent.com/sabamdarif/termux-desktop/main/setup-termux-desktop)
tx11start
tx11stop
```

## Coût et pièges
Android 8 ou plus, 3 Go de RAM, 3 à 4 Go de stockage, Termux de GitHub ou F-Droid. Désactiver le Phantom Process Killer sur Android 12 et plus.
L'installation exécute un script distant.

## Ce que ce n'est pas
Pas un vrai système Linux natif : il vit dans Termux. PACMAN est signalé comme peu testé.

## Alternatives
- LinuxDroidMaster/Termux-Desktops : cité comme source d'inspiration.
- phoenixbyrd/Termux_XFCE : variante centrée sur Xfce.

## Pour toi
À ignorer : confort mobile, sans usage pour un travail data ou MLOps sérieux.

