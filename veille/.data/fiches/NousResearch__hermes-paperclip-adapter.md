---
schema: 1
depot: NousResearch/hermes-paperclip-adapter
source_readme_sha: 4c9894eb6c4262b5
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node, clé d'API, version de Python, service tiers]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# NousResearch/hermes-paperclip-adapter

> **Adaptateur** qui fait tourner l'agent Hermes comme employé dans l'orchestrateur Paperclip.

## Le problème
Paperclip ne pilote pas Hermes sans pont : lancement, sessions, coûts et affichage à gérer.

## Ce que ça fait vraiment
Lance `hermes chat -q` à chaque battement et renvoie résultats, coût et usage à Paperclip.
Transforme la sortie brute en cartes d'outils lisibles et reprend les sessions précédentes.
Fusionne les compétences de Paperclip et de `~/.hermes/skills/`.

## Comment c'est branché
```mermaid
flowchart TD
  A["src/index.ts"] --> C["src/server/index.ts"]
  C --> D["server/execute.ts"]
  C --> E["server/detect-model.ts"]
  C --> F["server/skills.ts"]
  D --> I["ui/parse-stdout.ts"]
  A --> H["ui/build-config.ts"]
```

## Essayer
```bash
npm install hermes-paperclip-adapter
pip install hermes-agent
```

## Coût et pièges
Clé d'un fournisseur de modèles à ta charge, Python 3.10 ou plus et un serveur Paperclip à modifier.
L'agent dispose du terminal et des fichiers : restreindre les jeux d'outils. Peu de mouvement depuis avril 2026.

## Ce que ce n'est pas
Ni l'agent ni l'orchestrateur, seulement le pont entre les deux.
La comparaison avec Claude Code et Codex dans le README vient de l'éditeur.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller si tu évalues l'orchestration d'agents : utile seulement avec Paperclip, et 143 issues ouvertes invitent à la prudence.

