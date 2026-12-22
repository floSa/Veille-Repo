# lvgalvao/data-engineering-roadmap

> Data and AI engineering **curriculum in Portuguese**, with code and projects, for training yourself.

## The problem
Learning data engineering means chaining SQL, Python, orchestration and cloud with no guiding thread.
Isolated tutorials do not show complete projects.

## What it actually does
It arranges in numbered folders the fundamentals, advanced Python, SQL with dbt, Airflow, AWS and engineering and AI topics (FastAPI, Kafka, Terraform).
Nine practical projects cover, for example, processing a billion rows, quality with DuckDB or agents on Databricks.
It is the material for a paid course tied to a university extension programme.

## How it is wired
```mermaid
flowchart TD
  fnd["02-fundamentos-dados"] --> py["03-python-avancado-para-dados"]
  py --> sql["04-sql-analytics-dbt-core"]
  sql --> deia["05-engenharia-de-dados-e-ia"]
  aws["06-cloud-aws-para-dados"] --> deia
  deia --> prj["01-projetos"]
  prj --> dbx["01-projetos/09-databricks-ai-project"]
```

## Trying it
```bash
git clone https://github.com/lvgalvao/data-engineering-roadmap.git
cd data-engineering-roadmap
```

## Cost and gotchas
Reading the code is free, the supervised course is paid. The AWS or Databricks projects can generate a bill on your account.
With no declared licence, reusing the code is not permitted by default.

## What it is not
It is neither a library nor a reusable project template.
The content is in Portuguese.

## Alternatives
No alternative named in the README.

## For you
Keep it handy for its practical dbt, Airflow and Databricks examples, but without copying code since there is no licence.
