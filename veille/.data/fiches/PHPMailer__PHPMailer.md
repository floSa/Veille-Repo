---
schema: 1
depot: PHPMailer/PHPMailer
source_readme_sha: 5a00934a50f21e97
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# PHPMailer/PHPMailer

> **Classe PHP d'envoi d'e-mails** avec SMTP intégré, pour développeurs web.

## Le problème
La fonction `mail()` de PHP ne gère ni l'authentification ni les pièces jointes, et se prête aux erreurs.

## Ce que ça fait vraiment
Elle compose et valide les messages, avec HTML, pièces jointes, DKIM et S/MIME.
Envoi par SMTP avec TLS et OAuth2, protection contre l'injection d'en-têtes.
Messages d'erreur traduits en plus de 50 langues.

## Comment c'est branché
```mermaid
flowchart TD
  A["application PHP"] --> P["PHPMailer.php"]
  P --> S["SMTP.php"]
  S --> Sv["serveur SMTP"]
  S --> O["OAuth.php"]
  P --> E["Exception.php"]
  P --> L["language/"]
```

## Essayer
```bash
composer require phpmailer/phpmailer
```

## Coût et pièges
PHP 5.5 ou plus, et un serveur SMTP avec ses identifiants. XOAUTH2 demande des dépendances en plus.
Licence LGPL-2.1.

## Ce que ce n'est pas
Pas un serveur de messagerie ni un service d'envoi en masse.
La branche 5.2 n'est plus maintenue.

## Alternatives
- Symfony Mailer : citée par les auteurs comme autre bibliothèque sérieuse.
- Laminas/Mail : option du même type.

## Pour toi
À ignorer : utile seulement en PHP ; un pipeline data envoie ses alertes autrement.

