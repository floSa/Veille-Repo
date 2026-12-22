---
schema: 1
depot: sumruler/typora-theme-phycat
source_readme_sha: 75a0fa57f020c760
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# sumruler/typora-theme-phycat

> **Série de thèmes clairs et sombres** pour Typora, destinée à ceux qui écrivent en Markdown.

## Le problème
Les thèmes par défaut de Typora distinguent peu les niveaux de titres et l'export HTML perd parfois le style voulu.

## Ce que ça fait vraiment
Fournit des feuilles CSS : une base claire ou sombre, puis un fichier par palette (huit claires, trois sombres annoncées). Le style couvre titres, listes, plan, blocs de code et tâches. La numérotation et le fond se règlent dans le CSS. Un Theme Studio en HTML génère de nouvelles palettes.

## Comment c'est branché
```mermaid
flowchart TD
  ST["Phycat Theme Studio.html"] --> CH["phycat-cherry.css"]
  PL["phycat/phycat.light.css"] --> CH
  PD["phycat/phycat.dark.css"] --> VA["phycat-vampire.css"]
  CH --> DM["demo/demo-cherry.html"]
  VA --> DM
  DM --> DI["demo/index.html"]
```

## Essayer
Aucune commande d'installation. Télécharger la version publiée, copier le dossier `phycat` et les fichiers `.css` dans le dossier de thèmes de Typora, puis redémarrer.
```bash
%appdata%\Typora\themes
```

## Coût et pièges
Gratuit. Il faut Typora, un logiciel distinct. Une extension de numérotation peut dérégler les titres.

## Ce que ce n'est pas
Ni un éditeur, ni une extension qui ajoute des fonctions : uniquement du style. Le README ne cite que le chemin Windows.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf si vous rédigez vos notes dans Typora, car cela ne change que l'apparence.

