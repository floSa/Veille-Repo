---
schema: 1
depot: Yu9191/wloc
source_readme_sha: 19981838a300bbb7
ecrite_le: 2026-12-23
nature: extension
deploiement: autre
prerequis: [service tiers]
cout: freemium
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# Yu9191/wloc

> **Modules pour proxy iOS** remplaçant la position réseau renvoyée par Apple sur son appareil.

## Le problème
iOS ne permet pas de choisir la position issue du WiFi et des antennes.
La simuler demande d'intercepter et de modifier la réponse du service de localisation d'Apple.

## Ce que ça fait vraiment
Un script intercepte la réponse `/clls/wloc` et remplace les coordonnées dans le protobuf.
Une page web, servie par un Worker Cloudflare, permet de choisir le point ou de coller un lien de carte, avec conversion GCJ-02 vers WGS84.
La position est conservée dans le stockage de l'application proxy.

## Comment c'est branché
```mermaid
flowchart TD
  P[worker/src/page.js] --> I[worker/src/index.js]
  I --> A[worker/src/parse.js]
  P --> M[modules proxy Surge, Loon, QX, Stash]
  M --> S[wloc-settings.js]
  S --> W[wloc.js]
  W --> R[Réponse WLOC modifiée]
```

## Essayer
Abonner le module dans l'application proxy, puis, pour héberger sa propre page :
```bash
git clone https://github.com/Yu9191/wloc.git
cd wloc/worker
npm install
npx wrangler login
npm run deploy
```

## Coût et pièges
Demande une application proxy compatible et la confiance accordée à un certificat MITM, ce qui expose le trafic intercepté.
Selon le README, inutilisable à partir d'iOS 27 beta 6, avec des échecs signalés sur iOS 18 et 26. Quota gratuit Cloudflare : 100 000 requêtes par jour.

## Ce que ce n'est pas
Ne touche pas au GPS matériel, qu'iOS peut préférer quand le signal est bon.
Pas une application autonome, et pas fiable sur les versions récentes.

## Alternatives
Aucune alternative maintenue n'est proposée dans le README.

## Pour toi
Ignorer : bricolage mobile fragile, avec interception TLS, sans usage data, IA ou MLOps.

