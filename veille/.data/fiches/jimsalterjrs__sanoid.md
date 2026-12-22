---
schema: 1
depot: jimsalterjrs/sanoid
source_readme_sha: 199fed03b4beee44
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# jimsalterjrs/sanoid

> Gestion des instantanés ZFS par politique et réplication entre machines, pour administrateurs.

## Le problème
Créer, purger et répliquer des instantanés ZFS à la main finit par s'oublier. La sauvegarde manque alors au moment utile.

## Ce que ça fait vraiment
`sanoid` lit un fichier TOML, prend des instantanés et purge les anciens selon des modèles de rétention. Il surveille instantanés, santé et capacité des pools pour Nagios. `syncoid` réplique de façon incrémentale, en local ou par SSH, avec reprise. Des scripts peuvent s'exécuter avant et après.

## Comment c'est branché
```mermaid
flowchart TD
  C1["sanoid.conf"] --> S1["sanoid"]
  C2["sanoid.defaults.conf"] --> S1
  S1 --> S2["syncoid"]
  P["packages/debian"] --> S1
  T["tests/run-tests.sh"] --> S2
```

## Essayer
```bash
syncoid data/images/vm backup/images/vm
syncoid data/images/vm root@remotehost:backup/images/vm
```
La tâche cron documentée lance `/usr/local/bin/sanoid --cron`.

## Coût et pièges
Gratuit, mais ZFS est obligatoire. Des options comme `--force-delete` détruisent des jeux de données sur la cible.

## Ce que ce n'est pas
Ce n'est pas un outil de sauvegarde pour d'autres systèmes de fichiers. Les instantanés répliqués ne sont pas atomiques entre jeux de données.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : pertinent si vos données d'entraînement vivent sur un serveur ZFS, inutile sur du stockage objet en nuage.

