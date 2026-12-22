---
schema: 1
depot: resend/react-email
source_readme_sha: a05ffdaa0aaded70
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# resend/react-email

> **Composants React** pour écrire des e-mails HTML compatibles avec les clients courants.

## Le problème
Coder un e-mail impose des tableaux, du style archaïque et des différences entre Gmail, Outlook et les autres.

## Ce que ça fait vraiment
Fournit des composants (Button, Section, Markdown, Tailwind, etc.), un rendu HTML et un éditeur basé sur TipTap qui exporte HTML et texte brut. Le résultat s'envoie avec n'importe quel fournisseur : Resend, SendGrid, AWS SES et autres.

## Comment c'est branché
```mermaid
flowchart TD
  ED["packages/editor"] --> RE["packages/react-email"]
  RE --> RN["packages/render"]
  RE --> DEM["apps/demo"]
  RE --> DOC["apps/docs"]
  RN --> EX["examples"]
  CE["create-email"] --> PG["playground/emails"]
```

## Essayer
```sh
npm i react-email@latest
npx skills add resend/react-email
```

## Coût et pièges
Gratuit sous MIT. L'envoi passe par un fournisseur tiers, dont le compte et la facture sont à ta charge.

## Ce que ce n'est pas
Pas un service d'envoi ni un outil de campagne marketing. Il faut écrire en React et TypeScript.

## Alternatives
Non documenté.

## Pour toi
À surveiller si tes pipelines envoient des rapports par e-mail depuis une pile JavaScript, sinon un gabarit HTML Python suffit.

