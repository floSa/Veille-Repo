---
schema: 1
depot: resilience4j/resilience4j
source_readme_sha: 0555544d16d909e9
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# resilience4j/resilience4j

> Bibliothèque Java de tolérance aux pannes : circuit breaker, retry, rate limiter, bulkhead.

## Le problème
Un service distant lent ou en panne propage l'échec à ses appelants si rien ne coupe, ne limite ou ne rejoue l'appel.

## Ce que ça fait vraiment
Fournit des décorateurs composables autour d'une fonction : CircuitBreaker, RateLimiter, Bulkhead, Retry, TimeLimiter, Cache, avec repli (fallback). Chaque patron émet des événements consommables, des modules existent pour Spring Boot, Feign, RxJava et Reactor.

## Comment c'est branché
```mermaid
flowchart TD
  APP["Application"] --> DEC["Decorators.java"]
  DEC --> CB["Circuit Breaker"]
  DEC --> RL["Rate Limiter"]
  DEC --> BH["Bulkhead"]
  CB --> BE["Backend Service"]
  EV["Event Consumers"] --> M["Sliding Metrics"]
```

## Essayer
```bash
# Pas de commande shell : on ajoute la dépendance resilience4j-all
# (Maven Central) puis on décore un appel en Java :
# Decorators.ofSupplier(supplier).withCircuitBreaker(cb).withRetry(retry).decorate()
```

## Coût et pièges
Gratuit. Resilience4j 3 exige Java 21 (absent de la liste des prérequis). Une instance distincte par service protégé est exigée pour le circuit breaker, le bulkhead et le rate limiter.

## Ce que ce n'est pas
Pas un maillage de services ni un proxy : c'est une bibliothèque intégrée au code. L'auteur principal indique des réponses plus lentes, son travail se portant ailleurs.

## Alternatives
Hystrix : cité comme prédécesseur désormais abandonné. Polly : l'équivalent .NET dont le README s'inspire.

## Pour toi
À ignorer pour ton profil : bibliothèque Java pour services JVM, sans lien direct avec un pipeline data ou MLOps en Python.

