---
schema: 1
depot: ValveSoftware/Proton
source_readme_sha: 658deba79398c78d
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# ValveSoftware/Proton

> **Couche** de compatibilité fondée sur Wine pour lancer des jeux Windows via Steam sous Linux.

## Le problème
Les jeux réservés à Windows ne démarrent pas sous Linux.

## Ce que ça fait vraiment
Proton s'appuie sur Wine et des composants comme DXVK et vkd3d-proton.
`lsteamclient` relaie les appels de l'API Steam entre le jeu Windows et le client Steam.
Des variables d'environnement ajustent le comportement par jeu (journal, rendu, NVAPI).
Le code source sert aux utilisateurs avancés ; les autres utilisent la version livrée par Steam.

## Comment c'est branché
```mermaid
flowchart TD
  G["Jeu Windows"] --> W["Wine"]
  W --> R["winISteamRemoteStorage.c"]
  R --> P["steamclient_private.h"]
  R --> D["steamclient_generated.c"]
  D --> S["Client Steam"]
  M["steamclient_main.c"] --> S
```

## Essayer
```bash
git clone --recurse-submodules https://github.com/ValveSoftware/Proton.git proton
mkdir ../build && cd ../build
../proton/configure.sh --enable-ccache --build-name=my_build
make
```

## Coût et pièges
Gratuit. La compilation passe par Docker ou Podman et de nombreux sous-modules.
Licences multiples par composant : à respecter si tu redistribues une version. 5 277 issues ouvertes.

## Ce que ce n'est pas
Pas un émulateur matériel ni un logiciel à compiler pour jouer : Steam fournit déjà Proton.
La compatibilité varie selon les jeux.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Utile seulement pour jouer sous Linux ; aucune retombée pour un profil data ou MLOps.

