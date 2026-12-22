---
schema: 1
depot: Tencent-Hunyuan/Hy-MT2
source_readme_sha: b6cc17cb4294f0b4
ecrite_le: 2026-12-22
nature: modèle
deploiement: pip
prerequis: [GPU, version de Python]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# Tencent-Hunyuan/Hy-MT2

> **Famille de modèles de traduction** en 33 langues, qui suit des consignes, pour ingénieurs IA.

## Le problème
Un traducteur générique respecte mal glossaires, style, balises ou structure JSON.
Les gros modèles coûtent cher pour traduire en volume.

## Ce que ça fait vraiment
Trois tailles : 1.8B, 7B et 30B-A3B, avec variantes FP8 et GGUF, dont une 1.25 bit d'environ 440 Mo.
Des gabarits de prompt couvrent terminologie, style, délimiteurs et données structurées.
Le dépôt fournit le fine-tuning (DeepSpeed, LLaMA-Factory) et le banc IFMTBench à règles et juge LLM.

## Comment c'est branché
```mermaid
flowchart TD
  U["utilisateur"] --> M["modèles Hy-MT2"]
  D["jeux de test"] --> E["run_eval.py"]
  E --> S["scoring.py"]
  S --> V["rule_validators.py"]
  S --> J["llm_judge.py"]
  T["train.py DeepSpeed"] --> M
```

## Essayer
```bash
uv venv --python 3.12 --seed --managed-python
source .venv/bin/activate
git clone https://github.com/vllm-project/vllm.git
cd vllm
uv pip install --editable . --torch-backend=auto
vllm serve tencent/Hy-MT2-30B-A3B --tensor-parallel-size 1
```

## Coût et pièges
Licence à lire avant tout usage commercial. Le 30B demande un GPU sérieux et `transformers>=5.6.0`.
La GGUF 1.25 bit dépend d'un noyau STQ livré dans une PR de llama.cpp.

## Ce que ce n'est pas
Les comparaisons de qualité viennent des auteurs : à refaire sur tes langues et ton domaine.
Ce ne sont pas des modèles de conversation généralistes, et ils n'ont pas de prompt système par défaut.

## Alternatives
Non documenté : le README compare à d'autres modèles sans nommer de dépôt.

## Pour toi
À surveiller et à tester sur ton propre corpus, parce que la traduction à consignes en petit modèle est utile, mais la licence et les scores sont à vérifier.

