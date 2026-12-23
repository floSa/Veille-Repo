---
schema: 1
depot: TCM-Course-Resources/Practical-Ethical-Hacking-Resources
source_readme_sha: 3ea8ea99f8112a15
ecrite_le: 2026-12-23
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence non déclarée, dernier commit ancien]
verdict: ignorer
---

# TCM-Course-Resources/Practical-Ethical-Hacking-Resources

> **Liste de liens** accompagnant le cours de piratage éthique de TCM, pour ses élèves.

## Le problème
Les élèves d'un cours vidéo ont besoin de retrouver les liens cités.
Sans sommaire, ils les recherchent chapitre par chapitre.

## Ce que ça fait vraiment
Le README classe des liens par chapitre : prise de notes, réseau, laboratoire virtuel, Active Directory, vulnérabilités web, rapport.
Il pointe vers des outils tiers et un exemple de rapport de test d'intrusion.
Les dossiers python et bash contiennent de petits scripts d'exercice.

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md"] --> P["python/102.py"]
  R --> B["bash/ipsweep.sh"]
  R --> BOF["python/bof.py"]
  P --> M["python/math.py"]
  M --> S["python/port_scanner.py"]
  B --> W["bash/webrecon.sh"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Liens gratuits, mais le cours lui-même est hébergé sur TCM Academy et Udemy.
Dernier push en 2023 : les liens vers Kali 2019 et l'OWASP Top 10 de 2017 sont datés.

## Ce que ce n'est pas
Pas un cours autonome : c'est l'annexe d'une formation.
Aucune licence déclarée. Les techniques citées ne s'emploient que sur des systèmes autorisés.

## Alternatives
Aucune liste concurrente nommée dans le README.

## Pour toi
À ignorer : annexe datée d'un cours de sécurité offensive, hors du champ data et MLOps.

