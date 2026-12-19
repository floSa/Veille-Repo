---
schema: 1
depot: chamilo/chamilo-lms
source_readme_sha: a20facd649904c23
ecrite_le: 2026-12-19
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# chamilo/chamilo-lms

> Plateforme d'apprentissage en ligne (LMS) open source en PHP, pour écoles, entreprises et formateurs.

## Le problème
Organiser des cours, des quiz, des suivis de présence et des certificats demande une plateforme complète, souvent propriétaire.

## Ce que ça fait vraiment
LMS avec cours, parcours, quiz de plus de 20 types, devoirs, forums, présence, carnet de notes avec badges et certificats, SCORM, LTI, xAPI. Fonctions d'IA optionnelles (OpenAI, Grok, Gemini, Claude, DeepSeek) et connecteur MCP. Multilingue (plus de 60 langues), multi-locataire. Plus de 40 millions d'utilisateurs depuis 2010.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A[Navigateur] --> B[Apache + PHP 8.3+]
  B --> C[Symfony .env et config/packages]
  C --> D[(MariaDB / MySQL)]
  B --> E[API JWT /api]
  B --> F[Plugins et IA externes]
```

## Essayer
```bash
sudo apt install -y apache2 libapache2-mod-php mariadb-client mariadb-server unzip curl
cd /var/www
sudo wget https://github.com/chamilo/chamilo-lms/releases/download/v2.0.3/chamilo-2.0.3.tar.gz
sudo tar zxf chamilo-2.0.3.tar.gz
```
Ensuite, l'assistant web d'installation.

## Coût et pièges
Besoin réel : PHP 8.3 à 8.5, MariaDB 10 ou MySQL 5.7, serveur web, 2 vCPU et 4 Go. Les fonctions d'IA exigent des abonnements externes. Aucun test de charge n'est publié. 561 issues ouvertes.

## Ce que ce n'est pas
Pas un outil de data science. Le titre du README annonce Chamilo 3 mais l'installation décrite télécharge la 2.0.3. Les rôles et permissions sont encore en bêta.

## Alternatives
- Moodle : le README parle d'import de cours Moodle, sans le recommander.

## Pour toi
À ignorer : plateforme de formation, pertinente seulement si tu dois en déployer une ; rien pour un travail data, IA ou MLOps.

