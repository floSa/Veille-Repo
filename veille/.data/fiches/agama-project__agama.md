---
schema: 1
depot: agama-project/agama
source_readme_sha: dd513124f8874193
ecrite_le: 2026-12-19
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# agama-project/agama

> Nouvel installateur Linux par services, né dans l'équipe YaST, pour SUSE et openSUSE.

## Le problème
YaST est ancien : architecture complexe, interfaces modernes difficiles, partage de logique avec Salt ou Ansible pénible.

## Ce que ça fait vraiment
Installateur Linux décomposé en services, avec une interface web dans le navigateur local ou à distance. S'essaye via une image ISO live à démarrer dans une machine virtuelle. L'accès distant se fait en `https://$IP` ou `https://agama.local`. Il doit aussi servir à de futurs projets SUSE.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart TD
  A["ISO live"] --> B["Services Agama"]
  B --> C["Serveur web"]
  C --> D["Interface web"]
  D --> E["Navigateur local ou distant"]
```

## Essayer
Aucune commande documentée : télécharger l'ISO sur l'openSUSE Build Service, la démarrer en machine virtuelle, puis ouvrir `https://$IP` ou `https://agama.local`.

## Coût et pièges
Gratuit. Une VM ou une machine à installer. Alerte du README : ne pas utiliser les noms `.local` sur un réseau non fiable, un attaquant peut voler le mot de passe root.

## Ce que ce n'est pas
Ce n'est pas un outil d'IA ni de configuration de cluster. Il remplace YaST sans en reprendre tout le périmètre.

## Alternatives
- YaST : installateur historique dont il prend la suite.

## Pour toi
Ignorer : installateur de système d'exploitation, utile seulement si tu administres des machines SUSE.

