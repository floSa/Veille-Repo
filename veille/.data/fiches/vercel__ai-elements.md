---
schema: 1
depot: vercel/ai-elements
source_readme_sha: 7fee8cb98032e7d8
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# vercel/ai-elements

> **Composants React** pour interfaces conversationnelles IA, basés sur shadcn/ui, pour développeurs Next.js.

## Le problème
Refaire à chaque projet les bulles de message, blocs de code et affichages de raisonnement d'un chat IA.

## Ce que ça fait vraiment
Une CLI copie des composants (conversation, message, bloc de code, saisie) dans ton projet, où tu peux les modifier.
Elle détecte le gestionnaire de paquets, lit un registre distant et s'appuie sur la CLI shadcn/ui.
Le projet passe sous shadcn/ui et doit être déprécié fin novembre 2026, date déjà dépassée.

## Comment c'est branché
```mermaid
flowchart TD
  SH["shadcn-ui button.tsx"] --> EL["elements message.tsx"]
  EL --> PI["prompt-input.tsx"]
  EL --> EX["examples chatbot.tsx"]
  EL --> REG["api/registry/component/route.ts"]
  CLI["packages/cli/index.js"] --> REG
  EX --> CHAT["api/chat/route.ts"]
```

## Essayer
```bash
npx shadcn@latest init
npx ai-elements@latest
npx ai-elements@latest add message
```

## Coût et pièges
Gratuit, mais exige Node 18, Next.js avec AI SDK, shadcn/ui et Tailwind en variables CSS.
La clé AI Gateway de Vercel est recommandée, et l'usage des modèles est à ta charge.

## Ce que ce n'est pas
Pas un backend de chat ni un SDK de modèles : uniquement de l'interface.
Pas la version d'avenir : les nouveaux projets doivent prendre celle de shadcn/ui.

## Alternatives
- shadcn-ui/ui : reprend AI Elements et le remplace, à choisir pour tout nouveau projet.

## Pour toi
À ignorer : le dépôt est en fin de vie annoncée, va directement vers la version shadcn/ui.

