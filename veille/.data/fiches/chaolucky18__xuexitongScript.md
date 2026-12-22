---
schema: 1
depot: chaolucky18/xuexitongScript
source_readme_sha: 0b7ca32d642f55b0
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# chaolucky18/xuexitongScript

> **Script de lecture automatique** des vidéos de cours sur la plateforme chinoise Xuexitong.

## Le problème
L'utilisateur veut enchaîner les vidéos d'un cours sans cliquer.

## Ce que ça fait vraiment
Lance la vidéo, passe à la sous-section suivante et tente de sauter les pages de quiz.
Se colle dans la console ou s'installe avec Tampermonkey.
Une variante appelle l'API DeepSeek via un service local pour aider aux exercices.

## Comment c'est branché
```mermaid
flowchart TD
  V3["v3_optimized.js"] --> BUILD["build-userscript.mjs"]
  BUILD --> USER["v3_optimized.user.js"]
  VER["verify-v3.mjs"] --> V3
  CON["xuexitong-console.js"] --> DLOC["deepseek-local.mjs"]
  DLOC --> REQ["deepseek-request.mjs"]
```

## Essayer
```bash
node scripts/build-userscript.mjs
node tests/verify-v3.mjs
```

## Coût et pièges
Contourne le suivi attendu d'un cours : risque de sanction par la plateforme ou l'établissement.
La variante assistée demande une clé DeepSeek à ta charge. Aucune licence.

## Ce que ce n'est pas
Pas un outil d'apprentissage.
Il dépend de la structure de la page, qui peut changer.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : triche aux cours sur une plateforme précise, sans valeur technique pour toi.

