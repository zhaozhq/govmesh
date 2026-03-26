# GovMesh

[![Go Version](https://img.shields.io/badge/go-1.22+-blue.svg)]()
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)]()

> Lightweight Service Governance Mesh

GovMesh is a sidecar-based proxy that unifies service discovery and governance across multiple registries such as **Nacos, Consul, Eureka**, and more.

---

## Why GovMesh?

- 🪶 Lightweight ( < 20MB memory )
- 🔌 Multi-registry support
- 🚀 No Kubernetes required
- 🧩 Unified governance API
- 🔄 Easy migration between registries

---

## Architecture
────────────┐

│  Consumer  │

└─────┬──────┘

│

┌─────▼──────────────┐

│   GovMesh Sidecar  │

│  - Discovery       │

│  - Routing         │

│  - Load Balancing  │

└─────┬──────────────┘

│

┌─────▼──────────────┐

│   Registry A/B/C   │

└────────────────────┘
---

## Quick Start
bash
./govmesh --config config.yaml
---

## Roadmap

- [x] v0.1: Nacos + Consul support
- [ ] v0.2: Eureka adapter
- [ ] v0.3: Traffic routing & weight
- [ ] v0.4: Metrics & Prometheus

---

## License

Apache 2.0
