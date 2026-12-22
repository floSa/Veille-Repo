---
schema: 1
depot: moabukar/tech-vault
source_readme_sha: ec91cb702e8d0337
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# moabukar/tech-vault

> **Recueil de questions d'entretien et d'exercices DevOps**, pour candidats et recruteurs techniques.

## Le problème
Réviser Linux, réseau, cloud et Kubernetes avant un entretien sans fil conducteur est long.

## Ce que ça fait vraiment
Questions avec réponses par thème, quiz et défis pratiques Docker, Terraform, Ansible et Helm.
Des scripts tirent une question au hasard.

## Comment c'est branché
```mermaid
flowchart TD
  RD["README.md"] --> QZ["quiz/networking.md"]
  RD --> DS["dsa-challenges"]
  RD --> DC["devops-challenges/code"]
  GO["misc/go/random.go"] --> RD
  PY["misc/py/randomiser.py"] --> RD
```

## Essayer
Aucune commande d'installation lisible dans l'extrait ; lecture directe.

## Coût et pièges
Gratuit. Les réponses sont à recouper : par exemple `netstat` et `telnet` sont des outils datés.

## Ce que ce n'est pas
Pas un cours progressif ni une certification ; rien de spécifique au MLOps dans l'extrait.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Utile pour réviser la partie infrastructure d'un entretien MLOps ; insuffisant pour la partie modèles et données.

