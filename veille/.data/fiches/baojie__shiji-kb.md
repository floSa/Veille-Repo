---
schema: 1
depot: baojie/shiji-kb
source_readme_sha: 3e04646c1c9b0070
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: surveiller
---

# baojie/shiji-kb

> Graphe de connaissances des Mémoires historiques chinois, construit par agents LLM, avec sa méthode.

## Le problème
Un texte ancien de 577 000 caractères ne permet ni recoupement ni requête. L'annotation manuelle prendrait des mois.

## Ce que ça fait vraiment
Il publie entités, événements et relations annotés, un lecteur en ligne, des frises et un wiki entretenu par agent. La méthode tient dans des fichiers SKILL exécutés par l'IA, avec des cycles de réflexion qui corrigent les erreurs. Des mesures de convergence sont rapportées par l'auteur.

## Comment c'est branché
```mermaid
flowchart TD
  T["Texte du Shiji"] --> A["kg/entities"]
  A --> E["kg/events"]
  E --> R["kg/relations"]
  A --> H["render_shiji_html.py"]
  E --> W["wiki/scripts"]
  S["wiki/server/serve.py"] --> W
```

## Essayer
```bash
git clone https://github.com/baojie/shiji-kb.git
cd shiji-kb
pip install -r requirements.txt
python generate_all_chapters.py
python3 wiki/server/serve.py wiki/public 8000
```

## Coût et pièges
Lire est gratuit ; refaire le pipeline consomme des jetons LLM. Le README annonce CC BY-NC-SA pour les données, non détectée par GitHub.

## Ce que ce n'est pas
Ce n'est pas une source historique validée : l'auteur reconnaît des erreurs d'annotation et de relations. Le contenu est en chinois.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : la boucle annotation, contrôle, réflexion est un cas concret à transposer à vos corpus.

