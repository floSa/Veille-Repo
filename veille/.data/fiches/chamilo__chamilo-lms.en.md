# chamilo/chamilo-lms

> Open source online learning platform (LMS) in PHP, for schools, companies and trainers.

## The problem
Organizing courses, quizzes, attendance tracking and certificates requires a complete platform, often proprietary.

## What it actually does
LMS with courses, learning paths, quizzes of more than 20 types, assignments, forums, attendance, a gradebook with badges and certificates, SCORM, LTI, xAPI. Optional AI features (OpenAI, Grok, Gemini, Claude, DeepSeek) and an MCP connector. Multilingual (more than 60 languages), multi-tenant. More than 40 million users since 2010.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A[Navigateur] --> B[Apache + PHP 8.3+]
  B --> C[Symfony .env et config/packages]
  C --> D[(MariaDB / MySQL)]
  B --> E[API JWT /api]
  B --> F[Plugins et IA externes]
```

## Trying it
```bash
sudo apt install -y apache2 libapache2-mod-php mariadb-client mariadb-server unzip curl
cd /var/www
sudo wget https://github.com/chamilo/chamilo-lms/releases/download/v2.0.3/chamilo-2.0.3.tar.gz
sudo tar zxf chamilo-2.0.3.tar.gz
```
Then, the web installation wizard.

## Cost and gotchas
Real requirements: PHP 8.3 to 8.5, MariaDB 10 or MySQL 5.7, a web server, 2 vCPUs and 4 GB. The AI features require external subscriptions. No load test is published. 561 open issues.

## What it is not
Not a data science tool. The README title announces Chamilo 3 but the installation described downloads 2.0.3. Roles and permissions are still in beta.

## Alternatives
- Moodle: the README mentions importing Moodle courses, without recommending it.

## For you
Ignore: a training platform, relevant only if you have to deploy one; nothing for data, AI or MLOps work.
