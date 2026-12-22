---
schema: 1
depot: klauspost/compress
source_readme_sha: 9ab5ba519eff25d2
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: surveiller
---

# klauspost/compress

> **Algorithmes de compression en Go**, remplaçants optimisés de la bibliothèque standard.

## Le problème
Les paquets gzip, zip et flate standard de Go limitent le débit des services qui compressent beaucoup.

## Ce que ça fait vraiment
zstd en Go pur, S2, snappy, lzw, huff0 et FSE, décompression Xpress. Les paquets deflate, gzip, zip et zlib reprennent la même API : il suffit de changer l'import, pour environ deux fois la vitesse standard. `gzhttp` compresse les échanges HTTP.

## Comment c'est branché
```mermaid
flowchart TD
  http["gzhttp/compress.go"] --> gz["gzip/gzip.go"]
  http --> zenc["zstd/encoder.go"]
  gz --> fl["flate/deflate.go"]
  zenc --> huff["huff0/compress.go"]
  zenc --> fse["fse/compress.go"]
  cpu["internal/cpuinfo"] --> asm["zstd/seqdec_amd64.s"]
```

## Essayer
```bash
go get github.com/klauspost/compress@latest
```

## Coût et pièges
Gratuit ; prend en charge la version courante de Go et les deux précédentes. Le mode sans état compresse presque toujours moins bien.

## Ce que ce n'est pas
Pas utilisable hors de Go. Le gain en décompression deflate est faible ; le constructeur de dictionnaires est expérimental.

## Alternatives
- pierrec/lz4 : compression LZ4 multithread.
- dsnet/compress : décompression brotli et écriture bzip2.
- cosnicolaou/pbzip2 : décompression bzip2 multithread.

## Pour toi
À surveiller si tu écris des services Go qui déplacent de gros volumes ; en Python, tu n'en profites qu'à travers les outils qui l'embarquent.

