# PHPMailer/PHPMailer

> **PHP email sending class** with built-in SMTP, for web developers.

## The problem
PHP's `mail()` function handles neither authentication nor attachments, and is prone to errors.

## What it actually does
It composes and validates messages, with HTML, attachments, DKIM and S/MIME.
Sending via SMTP with TLS and OAuth2, protection against header injection.
Error messages translated into more than 50 languages.

## How it is wired
```mermaid
flowchart TD
  A["application PHP"] --> P["PHPMailer.php"]
  P --> S["SMTP.php"]
  S --> Sv["serveur SMTP"]
  S --> O["OAuth.php"]
  P --> E["Exception.php"]
  P --> L["language/"]
```

## Trying it
```bash
composer require phpmailer/phpmailer
```

## Cost and gotchas
PHP 5.5 or later, and an SMTP server with its credentials. XOAUTH2 requires additional dependencies.
LGPL-2.1 licence.

## What it is not
Not a mail server or a bulk sending service.
The 5.2 branch is no longer maintained.

## Alternatives
- Symfony Mailer: cited by the authors as another serious library.
- Laminas/Mail: an option of the same kind.

## For you
Skip: only useful in PHP; a data pipeline sends its alerts differently.
