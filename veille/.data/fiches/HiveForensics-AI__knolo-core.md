---
schema: 1
depot: HiveForensics-AI/knolo-core
source_readme_sha: 58e7a3797837974f
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [matière insuffisante]
verdict: surveiller
---

# HiveForensics-AI/knolo-core

> Cadre ouvert pour empaqueter la connaissance d'agents en images vérifiables, épinglées par empreinte.

## Le problème
Le contexte donné aux agents est opaque et non reproductible : on ne sait pas quelle preuve a servi à une réponse, ni la rejouer.

## Ce que ça fait vraiment
Knolo emballe sources, passages et affirmations dans une « Knowledge Image » à racines SHA-256, vérifiable et migrable depuis V4. Le moteur KAR évalue le plus petit ensemble de preuves pour une proposition, avec un reçu rejouable. Aucun modèle n'est appelé : l'hôte le fournit. Le CLI sait chercher, installer et publier des paquets sur un Hub.

## Comment c'est branché
```mermaid
flowchart TD
    A["Sources et affirmations"] --> B["Image de connaissance V5"]
    B --> C["Vérifier"]
    B --> D["Requête déterministe"]
    B --> E["Source CEG puis graphe de preuves"]
    E --> F["KAR : ensemble minimal de preuves"]
    D --> G["Agents, produits, Studio"]
    F --> G
```

## Essayer
```bash
npx create-knolo-app my-knowledge-app
npm install -g @knolo/cli
knolo search "refund policy"
claude mcp add knolo -- npx -y @knolo/mcp@0.2.5 --config /absolute/knolo-mcp.json
```

## Coût et pièges
Gratuit. Il faut Node ; `knolo ask` demande un modèle fourni par toi (Ollama par défaut ou point d'accès compatible OpenAI). 1 083 issues ouvertes. README tronqué : le détail de la fin n'a pas été lu.

## Ce que ce n'est pas
« Vérifié » ne veut pas dire « vrai » : c'est un contrôle d'intégrité. Les paquets de domaine (contrats, politique, opérations) restent à revoir par un humain avant d'être fiables.

## Alternatives
Aucune alternative nommée dans le README (des adaptateurs LangChain et LlamaIndex sont fournis).

## Pour toi
À surveiller : la traçabilité des preuves intéresse les chaînes RAG auditées, mais la surface est vaste et jeune, avec une charge de tickets élevée.

