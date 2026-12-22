---
schema: 1
depot: jdan/98.css
source_readme_sha: 848fd0677145f955
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [dernier commit ancien]
verdict: ignorer
---

# jdan/98.css

> **Feuille de style** qui donne à du HTML sémantique l'apparence de Windows 98.

## Le problème
Reproduire fidèlement une vieille interface à la main demande des dizaines de détails de bordures et de polices.

## Ce que ça fait vraiment
Un seul fichier CSS stylise fenêtres, barres de titre et composants à partir de HTML sémantique.
Aucun JavaScript embarqué : il s'emploie avec n'importe quel framework.
Il se charge depuis unpkg, npm ou les releases.
Un script de build compile `style.css` et génère le site de documentation.

## Comment c'est branché
```mermaid
flowchart TD
  fonts["fonts/src ms-sans-serif"] --> style["style.css"]
  style --> build["build.js"]
  pkg["package.json"] --> build
  build --> ejs["docs/index.html.ejs"]
  srv["server.js"] --> ejs
  ejs --> dcss["docs/docs.css"]
```

## Essayer
```bash
npm install 98.css
npm install
npm start
```

## Coût et pièges
Gratuit, sous MIT. Le dernier push date de septembre 2025.
Le lien unpkg sans numéro de version suit la dernière publication : mieux vaut la figer.

## Ce que ce n'est pas
Pas une bibliothèque de composants interactifs : le comportement des fenêtres et des onglets reste à écrire.
Pas un thème moderne ni accessible par défaut garanti ; le README n'en dit rien.

## Alternatives
- XP.css : même principe pour l'apparence de Windows XP.
- 7.css : même principe pour Windows 7.

## Pour toi
À ignorer : gadget esthétique, au mieux pour habiller une démo, sans aucun rapport avec la data ou l'IA.

