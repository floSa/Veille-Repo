---
schema: 1
depot: tmux/tmux
source_readme_sha: 9fb75e6c7f10c25b
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: adopter
---

# tmux/tmux

> **Un multiplexeur de terminaux qui garde les sessions vivantes après déconnexion.**

## Le problème
Une coupure SSH tue un entraînement ou un script lancé au premier plan.
Gérer plusieurs terminaux à distance devient vite confus.

## Ce que ça fait vraiment
Il crée et contrôle plusieurs terminaux depuis un seul écran.
On détache la session, elle continue en arrière-plan, puis on la rattache.
Il fonctionne sur Linux, macOS, les BSD et Solaris.

## Comment c'est branché
```mermaid
flowchart TD
  C["client.c"] --> S["serveur tmux"]
  S --> SE["session.c"]
  S --> W["window.c"]
  W --> L["layout.c"]
  SE --> T["tty.c"]
  S --> CMD["cmd.c"]
```

## Essayer
```bash
git clone https://github.com/tmux/tmux.git
cd tmux
sh autogen.sh
./configure && make
sudo make install
```

## Coût et pièges
Gratuit. La compilation demande libevent 2, ncurses, un compilateur C, make, pkg-config et yacc.

## Ce que ce n'est pas
Pas un émulateur de terminal : il tourne à l'intérieur d'un terminal.
Il ne survit pas au redémarrage de la machine.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À adopter : sur un serveur GPU distant, il évite de perdre un travail long à la première coupure réseau.

