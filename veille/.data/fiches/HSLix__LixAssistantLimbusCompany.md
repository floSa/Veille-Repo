---
schema: 1
depot: HSLix/LixAssistantLimbusCompany
source_readme_sha: cf48dc2fb1b2eee5
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# HSLix/LixAssistantLimbusCompany

> **Assistant d'automatisation** du jeu Limbus Company sur PC, pour ses joueurs.

## Le problème
Les tâches répétitives du jeu prennent du temps chaque jour.

## Ce que ça fait vraiment
Reconnaît les écrans par image et OCR, puis pilote souris et clavier.
Automatise expérience, fil et donjon miroir, avec rotation d'équipes.
Une couche agent exposée en MCP sert à créer ou réparer des workflows.

## Comment c'est branché
```mermaid
flowchart TD
  GUI["gui.py"] --> APP["application.py"]
  APP --> RT["runtime.py"]
  RT --> REC["recognition.py et ocr.py"]
  RT --> CTL["control.py"]
  MCP["mcp_server.py"] --> RT
  FIX["agent_repair.py"] --> RT
```

## Essayer
Aucune commande documentée : télécharger `LALC.zip`, décompresser et lancer `LixAssistantLimbusCompany.exe`.

## Coût et pièges
Windows et le jeu sur Steam. Le canal de téléchargement MirrorChan demande un CDK.
L'automatisation d'un jeu peut contrevenir à ses conditions d'usage.

## Ce que ce n'est pas
Ce n'est pas une modification du jeu.
Le combat n'est que semi-automatique.

## Alternatives
AhabAssistantLimbusCompany : autre script PC entièrement automatique.
MAALimbusCompany : version MAA pour émulateurs Android.

## Pour toi
À ignorer, sauf curiosité pour la réparation de workflows par agent, car l'usage reste un jeu.

