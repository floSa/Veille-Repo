---
schema: 1
depot: builtbybel/CrapFixer
source_readme_sha: f81f3c0788cd2a03
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# builtbybel/CrapFixer

> **Application Windows** qui désactive publicités, collecte de données et applications préinstallées, pour utilisateurs.

## Le problème
Windows 11 arrive avec des publicités dans le menu Démarrer, de la collecte de données et des applications non demandées.
Les désactiver une par une prend du temps.

## Ce que ça fait vraiment
On clique sur « Analyze » : les réglages recommandés apparaissent en rouge, ceux déjà optimisés en gris.
« Run Fixer » les applique ; l'auteur indique que presque tout est réversible.
Aide par clic droit ou F1, retrait d'applications Appx et envoi facultatif du journal à un analyseur en ligne.

## Comment c'est branché
```mermaid
flowchart TD
  MF["MainForm.cs"] --> TW["TweakerView.cs"]
  TW --> TS["TweakerService.cs"]
  TS --> P1["Wintweak2Parser.cs"]
  P1 --> INI1["Wintweak2.ini"]
  TS --> RG["RegistryService.cs"]
  MF --> AS["AppxService.cs"]
  AS --> INI2["Winappx.ini"]
```

## Essayer
```bash
git clone https://github.com/builtbybel/CFixer.git
msbuild CFixer.sln /p:Configuration=Release
```
Ou télécharger la dernière version depuis les Releases et extraire l'archive.

## Coût et pièges
Gratuit (dons). Droits administrateur nécessaires pour certaines corrections du registre.
La compilation exige Visual Studio 2022 et une référence manuelle à `Windows.winmd`.

## Ce que ce n'est pas
Pas un outil d'administration de parc : les anciens scripts d'entreprise ont été retirés.
Pas un antivirus ni un nettoyeur de disque complet.

## Alternatives
Aucune nommée dans le README hors CCleaner, qui n'est cité que comme comparaison historique.

## Pour toi
À ignorer sauf pour nettoyer un poste Windows personnel : rien ici ne concerne la data ou le MLOps.

