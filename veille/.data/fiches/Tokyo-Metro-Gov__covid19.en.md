# Tokyo-Metro-Gov/covid19

> Official Tokyo website displaying COVID-19 monitoring charts, now archived.

## The problem
Inform the Tokyo public about the evolution of COVID-19 indicators with an open, contributory site.

## What it actually does
The README (in Japanese) points to documents on contributing, principles of action, translations and derived sites. From the code, a Nuxt site displays Chart.js charts from `data/data.json`, with generated converters, several languages and a Firebase deployment.

## How it is wired
```mermaid
flowchart TD
  A["data/data.json"] --> B["DataRepository.ts"]
  C["generateDataConverters.ts"] --> D["convertData.ts"]
  D --> B
  B --> E["CardsFeatured.vue"]
  E --> F["TimeBarChart.vue"]
  G["nuxt.config.ts"] --> H["pages/index.vue"]
```

## Trying it
```bash
# Aucune commande dans le README : voir les « informations pour développeurs ».
```

## Cost and gotchas
Free. The repository is archived, last push in June 2023: the data is no longer updated. The Nuxt build requires Node, whose version is not given in the README.

## What it is not
Not a maintained dataset nor a tool reusable as is: it is a site frozen in time.

## Alternatives
No alternative named in the README (derived sites are mentioned without names).

## For you
Ignore: archived and without live data; barely useful as an example of a Nuxt dashboard.
