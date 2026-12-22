# ice-blockchain/ion-framework

> **Flutter application** for creating and deploying cross-platform decentralized applications.

## The problem
Building a DApp on several systems multiplies the identity, exchange and interface code.

## What it actually does
Monorepo managed by Melos: business code in `lib/app`, packages for identity, swapping, token analytics and content labeling.
Local data via drift schemas.
Targets iOS, Android, macOS, Windows and Linux.

## How it is wired
```mermaid
flowchart TD
MAIN["lib/main.dart"] --> LAPP["lib/app"]
LAPP --> IDC["ion_identity_client"]
LAPP --> SWAP["ion_swap_client"]
LAPP --> TOK["ion_token_analytics"]
LAPP --> DRIFT["drift_schemas"]
MELOS["melos.yaml"] --> IDC
```

## Trying it
```bash
./scripts/configure_env.sh staging
./scripts/asdf.sh
./scripts/bootstrap.sh
./scripts/generate_code.sh && ./scripts/generate_locales.sh
asdf exec flutter run --dart-define-from-file=.app.env
```

## Cost and gotchas
The environment files and keys are in a separate secrets repository: without it, the documented launch does not work.
Licence not identified by GitHub.

## What it is not
Not a ready-to-use framework for a third party despite its name: the README describes the setup of the internal application.

## Alternatives
None named in the README.

## For you
Skip, because access to the secrets is required and the blockchain field does not touch data or MLOps.
