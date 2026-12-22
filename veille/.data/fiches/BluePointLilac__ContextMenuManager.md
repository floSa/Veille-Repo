---
schema: 1
depot: BluePointLilac/ContextMenuManager
source_readme_sha: 1578f29b994b030c
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# BluePointLilac/ContextMenuManager

> **Gestionnaire du menu contextuel** de Windows, pour utilisateurs voulant le nettoyer ou le personnaliser.

## Le problème
Le clic droit de Windows s'encombre d'entrées ajoutées par les logiciels, pénibles à retirer dans le registre.

## Ce que ça fait vraiment
Active, désactive, renomme, change l'icône ou supprime des entrées pour fichiers, dossiers, Nouveau, Envoyer vers, Ouvrir avec, WinX et IE, et en ajoute de nouvelles. Il lit et modifie le registre.

## Comment c'est branché
```mermaid
flowchart TD
  P["Program.cs"] --> M["MainForm.cs"]
  M --> S["ShellList.cs"]
  M --> O["OpenWithList.cs"]
  S --> I["ShellItem.cs"]
  I --> R["RegistryEx.cs"]
  M --> U["Updater.cs"]
```

## Essayer
Aucune commande documentée : télécharger le zip ou l'exe depuis les releases GitHub ou Gitee.

## Coût et pièges
Gratuit. Demande .NET Framework 3.5 ou 4.0, et les modifications du registre peuvent déclencher une alerte Windows Defender.

## Ce que ce n'est pas
Pas un nettoyeur de logiciels mal désinstallés. L'auteur déconseille de cumuler plusieurs gestionnaires, et le support annoncé s'arrête à Windows 10.

## Alternatives
Non documenté.

## Pour toi
À ignorer, car c'est un réglage de poste Windows, sans dernier commit récent et sans lien avec ton métier.

