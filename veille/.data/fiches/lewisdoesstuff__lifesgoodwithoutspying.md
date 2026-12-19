---
schema: 1
depot: lewisdoesstuff/lifesgoodwithoutspying
source_readme_sha: 462e342b6e220ff7
ecrite_le: 2026-12-19
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# lewisdoesstuff/lifesgoodwithoutspying

> Application homebrew pour téléviseurs LG rootés qui coupe publicité, ACR et capture vocale.

## Le problème
Les téléviseurs LG webOS envoient des données publicitaires et de reconnaissance de contenu, et gardent des services vocaux actifs.

## Ce que ça fait vraiment
Génère un `/etc/hosts` qui bloque les domaines LG, arrête les services de pub, ACR, télémétrie et voix, puis monte des remplaçants inertes dessus. Efface les fichiers ACR et voix mis en tampon. Un filtre DNS facultatif et une réapplication au démarrage via le Homebrew Channel complètent l'ensemble.

## Comment c'est branché
```mermaid
flowchart TD
    A["App Homebrew Channel"] --> B["nospy-ctl.sh"]
    B --> C["/etc/hosts généré"]
    B --> D["Services arrêtés et remplacés par des stubs"]
    B --> E["Filtre DNS : option"]
    B --> F["Hook init.d au démarrage"]
```
Schéma simplifié d'après la fiche, sans diagramme fourni.

## Essayer
```sh
./build.sh
ares-install <périphérique> dist/*.ipk
rm -rf /var/lib/webosbrew/lifesgoodwithoutspying*
```

## Coût et pièges
Gratuit, mais il faut un téléviseur LG rooté avec le Homebrew Channel (webOS 4 ou plus). Le code est en grande partie généré par IA, de l'aveu de l'auteur. Désinstaller sans désactiver laisse des traces.

## Ce que ce n'est pas
Pas un outil pour téléviseur non rooté. Bloquer le service SDP peut empêcher l'ouverture du LG Content Store. Les services DNS chiffrés peuvent contourner le blocage.

## Alternatives
LG App Update Blocker, cité comme outil écrivant dans `/etc/hosts`.

## Pour toi
À ignorer : utile pour ta vie privée sur un téléviseur rooté, mais sans rapport avec un travail data, IA ou MLOps.

