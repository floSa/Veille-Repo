---
schema: 1
depot: lvgalvao/data-engineering-roadmap
source_readme_sha: 4e8174315d7f8397
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée]
verdict: surveiller
---

# lvgalvao/data-engineering-roadmap

> **Cursus en portugais** d'ingénierie des données et d'IA, avec code et projets, pour se former.

## Le problème
Apprendre l'ingénierie des données demande d'enchaîner SQL, Python, orchestration et cloud sans fil conducteur.
Les tutoriels isolés ne montrent pas de projets complets.

## Ce que ça fait vraiment
Il range par dossiers numérotés les fondamentaux, Python avancé, SQL avec dbt, Airflow, AWS et des sujets d'ingénierie et d'IA (FastAPI, Kafka, Terraform).
Neuf projets pratiques couvrent par exemple le traitement d'un milliard de lignes, la qualité avec DuckDB ou des agents sur Databricks.
C'est le support d'une formation payante liée à une extension universitaire.

## Comment c'est branché
```mermaid
flowchart TD
  fnd["02-fundamentos-dados"] --> py["03-python-avancado-para-dados"]
  py --> sql["04-sql-analytics-dbt-core"]
  sql --> deia["05-engenharia-de-dados-e-ia"]
  aws["06-cloud-aws-para-dados"] --> deia
  deia --> prj["01-projetos"]
  prj --> dbx["01-projetos/09-databricks-ai-project"]
```

## Essayer
```bash
git clone https://github.com/lvgalvao/data-engineering-roadmap.git
cd data-engineering-roadmap
```

## Coût et pièges
La lecture du code est gratuite, la formation encadrée est payante. Les projets AWS ou Databricks peuvent générer une facture à ta charge.
Sans licence déclarée, la réutilisation du code n'est pas autorisée par défaut.

## Ce que ce n'est pas
Ce n'est ni une bibliothèque ni un gabarit de projet réutilisable.
Le contenu est en portugais.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À garder sous le coude pour ses exemples pratiques dbt, Airflow et Databricks, mais sans recopier de code faute de licence.

