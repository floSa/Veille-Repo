---
schema: 1
depot: remzi-arpacidusseau/ostep-projects
source_readme_sha: eb7031b0f43d4128
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée, dernier commit ancien]
verdict: ignorer
---

# remzi-arpacidusseau/ostep-projects

> **Projets de travaux pratiques** d'un cours de systèmes d'exploitation, pour étudiants et autodidactes.

## Le problème
Comprendre processus, mémoire et concurrence par la seule lecture reste abstrait.
Il faut des exercices progressifs, avec des tests pour vérifier son code.

## Ce que ça fait vraiment
Propose des projets C sous Linux : utilitaires Unix, shell, allocateur mémoire, serveur web, MapReduce, vérificateur de système de fichiers.
Propose aussi des modifications du noyau pédagogique xv6 : ordonnancement par loterie, mémoire virtuelle, threads noyau.
Certains projets ont des scripts de test ; tous ne sont pas encore couverts.

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md"] --> A["initial-utilities/"]
  R --> D["processes-shell/"]
  R --> G["INSTALL-xv6.md"]
  G --> H["initial-xv6/"]
  L["tester/run-tests.sh"] --> M["processes-shell/test-wish.sh"]
  D --> M
```

## Essayer
```bash
git clone https://github.com/remzi-arpacidusseau/ostep-projects
cd ostep-projects/initial-utilities/wcat
gcc -o wcat wcat.c -Wall
./test-wcat.sh
```

## Coût et pièges
Gratuit ; il faut gcc et, pour les projets noyau, installer xv6 en suivant les notes fournies.
Aucune licence déclarée : la réutilisation des énoncés n'est pas autorisée par défaut.

## Ce que ce n'est pas
Pas des solutions : le code à écrire est le vôtre.
La couverture de tests est annoncée comme incomplète et le dernier push date de juillet 2024.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer sauf envie de combler des bases systèmes : utile à la culture, sans apport direct aux pipelines data ou MLOps.

