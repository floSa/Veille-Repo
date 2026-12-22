---
schema: 1
depot: github/email_reply_parser
source_readme_sha: 0df1a1f6439f7a4a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# github/email_reply_parser

> **Bibliothèque Ruby** qui extrait le texte utile d'une réponse e-mail, pour développeurs.

## Le problème
Une réponse e-mail traîne citations et signatures qui polluent le texte.
Les afficher ou les analyser telles quelles donne un résultat illisible.

## Ce que ça fait vraiment
`EmailReplyParser.parse_reply` renvoie le corps de la réponse sans les parties citées ni les signatures.
GitHub l'utilise pour afficher les commentaires créés par e-mail.
Les tests comparent un corpus d'e-mails à des sorties attendues.

## Comment c'est branché
```mermaid
flowchart TD
  EML["test/emails/*.txt"] --> TST["email_reply_parser_test.rb"]
  TST --> LIB["lib/email_reply_parser.rb"]
  RK["Rakefile"] --> ST["script/test"]
  ST --> TST
  GEM["email_reply_parser.gemspec"] --> LIB
```

## Essayer
```bash
gem install email_reply_parser
rake
```

## Coût et pièges
Gratuit, licence MIT, Ruby requis.
Les en-têtes de citation coupés sur plusieurs lignes et les langues autres que l'anglais sont mal gérés.

## Ce que ce n'est pas
Ce n'est pas un analyseur MIME : il travaille sur du texte brut déjà extrait.
Les signatures atypiques ne sont pas toujours détectées.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : l'idée sert à nettoyer un corpus d'e-mails avant un modèle, mais les limites sur les langues non anglaises imposent de tester.

