---
schema: 1
depot: jo32/tvbox-silicon
source_readme_sha: ce40ee08baad7251
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# jo32/tvbox-silicon

> **Lecteur natif des abonnements TVBox pour Apple TV, iPhone, iPad et Mac.**

## Le problème
Les abonnements TVBox sont pensés pour Android. Sur les appareils Apple, il manque un lecteur natif qui cherche dans toutes les sources à la fois.

## Ce que ça fait vraiment
Importe des abonnements JSON TVBox et des listes M3U ou TXT, et fusionne les sources.
Cherche dans toutes les sources, gère favoris, téléchargement hors ligne et lecture AVPlayer.
Exécute des plugins JSON, JavaScript, JAR et Python sur l'appareil, et lit des disques Quark, UC ou AList.

## Comment c'est branché
```mermaid
flowchart TD
  app["App - vues SwiftUI"] --> tv["Sources/TVCore - catalogues"]
  app --> med["Sources/TVMedia - vidéo"]
  tv --> jv["Runtime/JavaHost"]
  tv --> py["Runtime/PythonHost et NodeHost"]
  tv --> sv["Services/tmdb-match"]
  ts["Tests/TVCoreTests"] --> tv
```

## Essayer
```bash
export JAVA_HOME="$(/usr/libexec/java_home -v 19)"
Scripts/build-java-host.sh
Scripts/build-script-host.sh
Scripts/build-python-host.sh
xcodegen generate
open TVBox.xcodeproj
```

## Coût et pièges
Le Mac est en téléchargement libre, iPhone et Apple TV en bêta TestFlight ou en sideload, une offre Pro existe. Compiler demande Xcode, XcodeGen, JDK 19, Maven et uv. Des rapports d'erreur anonymes sont envoyés, désactivables.

## Ce que ce n'est pas
Ce n'est pas un service de contenus : le lecteur n'héberge rien et ne montre que les sources ajoutées. La responsabilité des droits sur ces sources revient à l'utilisateur.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer, car c'est un lecteur multimédia grand public sans usage pour la data ou l'IA.

