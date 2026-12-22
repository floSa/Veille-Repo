---
schema: 1
depot: liferay/liferay-portal
source_readme_sha: 72318f675ff05071
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [beaucoup de RAM]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# liferay/liferay-portal

> **Plateforme d'expérience numérique** en Java, pour les entreprises qui bâtissent portails et sites métier.

## Le problème
Bâtir un portail avec comptes, commerce et contenu demande beaucoup de briques à assembler.

## Ce que ça fait vraiment
Fournit Liferay DXP, avec des centaines de modules OSGi.
Les extraits analysés montrent accessibilité, comptes, tâches par lots, commerce, recherche Solr archivée et un opérateur cloud.
La construction produit un bundle Tomcat.

## Comment c'est branché
```mermaid
flowchart TD
  U["Utilisateur"] --> ACC["Accessibility menu"]
  IMP["Import task service"] --> EXP["Export task service"]
  AD["Search adapter"] --> DOC["Document executor"]
  AD --> CL["Solr client manager"]
  RET["Return authorization"] --> ORD["Commerce orders"]
```

## Essayer
```bash
git clone https://github.com/<your-github-user>/liferay-portal
cd liferay-portal
ant all
../bundles/tomcat-<version>/bin/startup.sh
```

## Coût et pièges
JDK 21 et Ant 1.10.14 requis. Le niveau gratuit demande une inscription ; SAML, MFA et clustering à grande échelle sont en abonnement Enterprise. La mémoire nécessaire n'est pas chiffrée dans le README.

## Ce que ce n'est pas
Pas un petit framework : le dépôt est énorme à construire.
La licence exacte reste à vérifier.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : portail d'entreprise Java sans fonction data ou IA mise en avant.

