---
schema: 1
depot: charlie12345/ROCmFPX
source_readme_sha: 04c01b56a45fdfd7
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [GPU]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# charlie12345/ROCmFPX

> **Fork de llama.cpp** ajoutant des formats de quantification 2 à 8 bits pour GPU AMD.

## Le problème
Les quantifications GGUF courantes visent un compromis général. Sur matériel AMD, on peut vouloir des formats et noyaux taillés pour lui.

## Ce que ça fait vraiment
Il ajoute des formats de poids ROCmFP2 à FP8, avec références CPU et noyaux HIP/ROCm et Vulkan, et du décodage spéculatif MTP. Seuls FP2 et FP4 sont annoncés optimisés et validés, sur Strix Halo. Les mesures publiées sont celles de l'auteur.

## Comment c'est branché
```mermaid
flowchart TD
  conv["convert_hf_to_gguf.py"] --> gguf["gguf-py"]
  gguf --> src["src/models"]
  fp["ggml/rocmfpx"] --> backend["ggml/src : HIP et Vulkan"]
  backend --> src
  src --> server["tools/server"]
```

## Essayer
```bash
git clone https://github.com/charlie12345/ROCmFPX.git
cd ROCmFPX && git checkout main
env JOBS=16 scripts/build-strix-rocmfp4-mtp.sh
build-strix-rocmfp4/bin/llama-quantize model-BF16.gguf model-ROCMFP4_FAST.gguf Q4_0_ROCMFP4_FAST
```

## Coût et pièges
GPU AMD requis et compilation locale. Les formats sont avec perte : comparer au modèle BF16 ou F16. AMD a fourni le matériel de développement.

## Ce que ce n'est pas
Ce n'est pas llama.cpp officiel, et les fichiers produits utilisent des formats propres au fork. Ce n'est pas utile sur GPU NVIDIA.

## Alternatives
Aucun dépôt alternatif nommé ; le README compare avec la quantification Q4_K_M.

## Pour toi
À surveiller si tu fais de l'inférence locale sur AMD ; le statut expérimental et le mainteneur unique déconseillent la production.

