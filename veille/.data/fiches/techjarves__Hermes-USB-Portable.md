---
schema: 1
depot: techjarves/Hermes-USB-Portable
source_readme_sha: 8699684de853cbf1
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# techjarves/Hermes-USB-Portable

> Lanceurs qui installent l'agent Hermes dans un dossier ou une clé USB, sans installation globale.

## Le problème
Installer un agent impose Python, Node et des fichiers éparpillés sur la machine hôte.

## Ce que ça fait vraiment
`launch.bat` ou `launch.sh` télécharge Python, Node et le code d'Hermes dans le dossier.
Redirige `HERMES_HOME` vers `data/` pour garder clés, sessions et mémoire sur le support.
Fonctionne avec des fournisseurs distants ou un Ollama déjà lancé.

## Comment c'est branché
```mermaid
flowchart TD
  BAT["launch.bat"] --> SW["setup-windows.ps1"]
  SH["launch.sh"] --> SU["setup-unix.sh"]
  SW --> DATA["data/"]
  SU --> DATA
  SW --> RW["reset-windows.ps1"]
  SU --> RU["reset-unix.sh"]
```

## Essayer
```bash
chmod +x launch.sh
./launch.sh
ollama pull qwen3.6
```

## Coût et pièges
Environ 1,5 Go pour Windows, 8 Go et plus pour trois systèmes. Les clés API sont stockées en clair dans `data/.env` : chiffrer la clé USB.

## Ce que ce n'est pas
Ce n'est pas l'agent lui-même, développé par Nous Research. Aucune licence déclarée, et le premier lancement exige le téléchargement des environnements.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : simple emballage sans licence, avec des secrets sur support amovible ; mieux vaut installer Hermes directement ou en conteneur.

