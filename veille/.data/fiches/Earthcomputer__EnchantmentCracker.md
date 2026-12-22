---
schema: 1
depot: Earthcomputer/EnchantmentCracker
source_readme_sha: e567dd52ce790a4c
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# Earthcomputer/EnchantmentCracker

> **Outil Minecraft** qui retrouve la graine d'XP pour choisir ses enchantements.

## Le problème
Les enchantements proposés par le jeu semblent aléatoires et coûtent de l'expérience.

## Ce que ça fait vraiment
On saisit ce qu'affiche la table d'enchantement ; le programme en déduit la graine.
Il prédit ensuite les résultats à partir de ses tables d'objets et d'enchantements.
Le calcul existe en Java et en code natif, avec une interface Swing traduite.

## Comment c'est branché
```mermaid
flowchart TD
  win["EnchCrackerWindow.java"] --> abs["AbstractSingleSeedCracker.java"]
  abs --> jv["JavaSingleSeedCracker.java"]
  abs --> nat["NativeSingleSeedCracker.java"]
  jv --> rnd["SimpleRandom.java"]
  win --> ench["Enchantments.java"]
  ench --> items["Items.java"]
```

## Essayer
```bash
git clone https://github.com/Earthcomputer/EnchantmentCracker
cd EnchantmentCracker
./gradlew build
```

## Coût et pièges
Gratuit ; Java obligatoire. Manipulation sujette aux erreurs, et les tutoriels peuvent dater par rapport à l'interface.

## Ce que ce n'est pas
Ce n'est pas un outil de sécurité : il ne vise que le générateur aléatoire du jeu.
Sur un serveur, son usage peut être interdit.

## Alternatives
- clientcommands : mod recommandé par l'auteur, moins sujet aux erreurs.

## Pour toi
À ignorer, sauf curiosité sur la reconstitution d'un générateur pseudo-aléatoire.

