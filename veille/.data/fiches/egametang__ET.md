---
schema: 1
depot: egametang/ET
source_readme_sha: 06a13cf6bbe94e76
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, licence à clauses commerciales, mainteneur unique]
verdict: ignorer
---

# egametang/ET

> **Framework C# client et serveur pour jeux en ligne Unity**, avec outillage pour agents de code.

## Le problème
Un MMO exige serveurs distribués, rechargement à chaud et tests de bout en bout difficiles à assembler.

## Ce que ça fait vraiment
Acteurs sur fibres, code partagé client et serveur, rechargement à chaud, tests avec bots.
Des analyseurs imposent les règles d'architecture et un pont Unity laisse une IA piloter l'éditeur.
Découpé en paquets `cn.etetet.*`.

## Comment c'est branché
```mermaid
flowchart TD
  MAN["Packages/manifest.json"] --> ST["cn.etetet.statesync"]
  MAN --> UB["cn.etetet.unitybridge"]
  MAN --> YF["cn.etetet.yiuiframework"]
  SC["Scripts/Publish.ps1"] --> MAN
  CL["CLAUDE.md"] --> UB
```

## Essayer
```bash
./Run.sh Config/StartConfig/192.168.12.188.txt
```

## Coût et pièges
Licence ET : apprentissage seulement, usage commercial payant (4999), certains paquets vendus à part.
.NET et Unity requis ; documentation surtout en chinois.

## Ce que ce n'est pas
Ce n'est pas un logiciel libre réutilisable.
Les performances et succès commerciaux cités sont les déclarations du projet.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : jeu en ligne sous licence restrictive ; seule l'idée d'encadrer les agents par des analyseurs mérite un coup d'œil.

