---
schema: 1
depot: aquasecurity/tracee
source_readme_sha: b3001e4ec1be7c51
ecrite_le: 2026-12-19
nature: outil
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# aquasecurity/tracee

> Outil de sécurité et d'observabilité en exécution sous Linux, basé sur eBPF, pour équipes plateforme et sécurité.

## Le problème
Sans visibilité sur ce que font les processus et conteneurs au niveau noyau, une activité suspecte passe inaperçue.

## Ce que ça fait vraiment
Des sondes eBPF capturent des événements système, traités en espace utilisateur, puis évalués par un moteur de signatures et de règles. Les résultats sortent par CLI, gRPC ou HTTP. Des intégrations conteneurs et Kubernetes (Helm), des métriques Prometheus et des tableaux de bord Grafana existent.

## Comment c'est branché
```mermaid
flowchart TD
  K["Kernel eBPF Probes pkg/ebpf"] --> L["Loader pkg/cmd/initialize"]
  L --> EV["pkg/events et events_pipeline"]
  EV --> SIG["pkg/signatures et tracee-rules"]
  EV --> API["pkg/server grpc http"]
  SIG --> API
  API --> OBS["pkg/metrics"]
```

## Essayer
```bash
docker run --name tracee -it --rm \
  --pid=host --cgroupns=host --privileged \
  -v /etc/os-release:/etc/os-release-host:ro \
  -v /var/run:/var/run:ro \
  aquasec/tracee:latest
helm repo add aqua https://aquasecurity.github.io/helm-charts/
helm install tracee aqua/tracee --namespace tracee --create-namespace
```

## Coût et pièges
Gratuit. Le conteneur tourne en mode privilégié avec les espaces de noms de l'hôte, ce qui exige des droits élevés ; Linux avec noyau compatible eBPF (page des prérequis). Les utilisateurs Mac doivent lire la FAQ dédiée.

## Ce que ce n'est pas
Un outil de détection défensive, pas de prévention : il observe et alerte. Pas pour Windows.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : utile si tu opères des clusters Kubernetes qui servent des modèles et veux de la détection runtime ; sinon c'est du périmètre sécurité.

