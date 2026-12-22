---
schema: 1
depot: etchdroid/etchdroid
source_readme_sha: d7ed54f314e24609
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft, télémétrie]
verdict: ignorer
---

# etchdroid/etchdroid

> Application Android qui écrit une image disque sur une clé USB, pour dépannage.

## Le problème
Quand l'ordinateur est en panne, on ne peut plus préparer de clé amorçable.
Le téléphone est alors le seul appareil disponible.

## Ce que ça fait vraiment
L'utilisateur choisit une image et une clé, puis confirme l'écriture.
Un service écrit les blocs sur le périphérique de stockage USB et remonte l'avancement à l'écran.
Deux variantes existent, avec une télémétrie différente : F-Droid sans, Google Play et GitHub avec.

## Comment c'est branché
```mermaid
flowchart TD
  MA["MainActivity.kt"] --> CO["ConfirmOperationActivity.kt"]
  CO --> WS["WorkerService.kt"]
  WS --> MD["EtchDroidUsbMassStorageDevice.kt"]
  MD --> BO["BlockDeviceOutputStream.kt"]
  WS --> PA["ProgressActivity.kt"]
  WS --> TEL["Telemetry.kt foss ou gplay"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. Les builds Play et GitHub collectent le nom des fichiers image ouverts et les identifiants USB.
La collecte se désactive dans le menu, ou s'évite avec la version F-Droid.

## Ce que ce n'est pas
Ce n'est pas un outil de sauvegarde ni un gestionnaire de partitions.
Il écrit une image sur une clé : le contenu précédent de la clé est à considérer comme perdu.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Utile en dépannage personnel, mais à ignorer pour la veille data / IA faute de lien avec le métier.

