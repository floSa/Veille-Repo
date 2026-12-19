---
schema: 1
depot: NeverBlink-OSS/ohi
source_readme_sha: c12a41a1f48c3d41
ecrite_le: 2026-12-19
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# NeverBlink-OSS/ohi

> Gestionnaire de paquets d'ontologies et boîte à outils LinkML rapide, en un seul binaire natif.

## Le problème
Trouver, versionner et verrouiller des ontologies, puis convertir des schémas LinkML, passe par des outils lents et dispersés.

## Ce que ça fait vraiment
`ohi` cherche et télécharge plus de 1000 ontologies depuis ohi.dev, dans plusieurs formats, avec dépendances et un fichier de verrouillage `ohi.lock.json`. `ohi linkml` valide un schéma et le convertit (JSON Schema, SHACL, OWL, Pydantic, TypeScript, Neo4j, etc.). Le README annonce 60 à 180 fois plus rapide que LinkML-Python. Bibliothèques pour Python, JS, JVM, Rust, C.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart TD
  A["Catalogue ohi.dev"] --> B["ohi get et add"]
  B --> C["ohi.yaml"]
  B --> D["ohi.lock.json"]
  E["Schéma LinkML"] --> F["ohi linkml"]
  F --> G["JSON Schema, SHACL, OWL, Pydantic"]
```

## Essayer
```bash
. <(curl -sSfL https://ohi.dev/install.sh)
ohi version
ohi search foaf
ohi get foaf/foaf --format owl-turtle
ohi linkml validate model.yaml
ohi linkml to json-schema model.yaml
```

## Coût et pièges
Gratuit, Apache-2.0. Le script d'installation est à lire avant exécution. La licence de chaque ontologie téléchargée est à vérifier.

## Ce que ce n'est pas
Pas un moteur de graphes de connaissances ni un raisonneur OWL. Le chiffre de vitesse vient du README, sans mesure vérifiée ici.

## Alternatives
- LinkML-Python : référence, plus lente selon le README.

## Pour toi
Surveiller : utile si tu modélises des données avec LinkML ou nourris des graphes de connaissances ; un greffon pour agents de code existe.

