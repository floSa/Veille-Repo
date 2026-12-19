---
schema: 1
depot: Jakeschincariol/replica-skill
source_readme_sha: 69c129d1eae2d617
ecrite_le: 2026-12-19
nature: outil
deploiement: autre
prerequis: [version de Python]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# Jakeschincariol/replica-skill

> Onze skills Claude pour reconstituer les fonctions d'une application existante, puis la rebaptiser et la lancer.

## Le problème
Reproduire le périmètre fonctionnel d'une application demande des étapes enchaînées : analyse, architecture, design, code, tests, marque, mise en ligne.

## Ce que ça fait vraiment
Chaque skill lit ce que le précédent a écrit dans un dossier `replica/` : reconnaissance, architecture, design, build, backend, tests, diff de parité, avis d'utilisateurs, marque, lancement, déploiement. Six outils Python sans dépendance : diff d'images, score de parité, contraste, analyse d'avis, balayage de marque, contrôle de fiche de store. Les tests des outils se lancent avec unittest.

## Comment c'est branché
```mermaid
flowchart LR
  REC["replica-recon"] --> ARC["replica-architect"]
  ARC --> DES["replica-design"]
  DES --> BLD["replica-build"]
  BLD --> TST["replica-test"]
  TST --> DIF["replica-diff"]
  DIF --> DEP["replica-deploy"]
```

## Essayer
```bash
/plugin marketplace add Jakeschincariol/replica-skill
/plugin install replica-skill@replica-skill
python3 -m unittest discover -s tests -v
```

## Coût et pièges
Gratuit, sans clé. Python 3.8 ou plus pour les outils. Une durée réelle élevée pour des apps complexes ; le README dit qu'un tableur n'est pas clonable. Le tout reste une chaîne de prompts, à contrôler à chaque étape.

## Ce que ce n'est pas
Pas un copieur de code : le README promet le clean-room, ni code, ni logo, ni contenu. Aucun avis juridique : fais vérifier marque et conditions avant de vendre.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : orienté clonage commercial d'applications grand public, sans rapport direct avec un travail data, IA ou MLOps.

