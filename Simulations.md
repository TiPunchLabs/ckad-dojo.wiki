# Simulations

## Overview

ckad-dojo includes **9 themed dojos** with a total of **178 questions** covering all CKAD exam domains. Each dojo features a unique thematic identity inspired by Japanese mythology.

Three dojos are themed after the **Shishin** (四神) — Celestial Guardians from East Asian mythology. The remaining six feature mythical creatures from Japanese folklore.

---

## The Nine Dojos

| # | Dojo | Emoji | Title | Questions | Points | Duration | Theme |
|:-:|------|:-----:|-------|:---------:|:------:|:--------:|-------|
| 1 | **Suzaku** | 🔥 | Phénix Vermillon du Sud | 21 (+1 preview) | 112 | 120 min | Constellation (Orion, Andromeda...) |
| 2 | **Byakko** | 🐯 | Tigre Blanc de l'Ouest | 20 | 105 | 120 min | Greek mythology (Olympus, Zeus...) |
| 3 | **Genbu** | 🐢 | Tortue Noire du Nord | 20 (+1 preview) | 105 | 120 min | Norse mythology (Odin, Thor...) |
| 4 | **Kappa** | 🐸 | Kappa des Rivières | 17 | 91 | 120 min | River/water (stream, pond...) |
| 5 | **Kirin** | 🦌 | Kirin Céleste | 20 | 105 | 120 min | Ocean (shell, ocean, reef...) |
| 6 | **Tengu** | 👺 | Tengu des Montagnes | 20 | 100 | 120 min | Mountain (peak, summit...) |
| 7 | **Tanuki** | 🦝 | Tanuki des Forêts | 20 | 100 | 120 min | Forest (grove, thicket...) |
| 8 | **Inari** | 🦊 | Inari des Moissons | 20 | 104 | 120 min | Harvest (harvest, grain...) |
| 9 | **Ryujin** | 🐲 | Ryujin des Profondeurs | 20 | 99 | 120 min | Sea (tide, wave, depths...) |

**Total**: 178 questions, 921 points, passing threshold 66% for all dojos.

---

## CKAD Domains Covered

The questions span all major CKAD exam domains:

| Domain | Topics |
|--------|--------|
| **Application Design & Build** | Pods, Deployments, Jobs, CronJobs, multi-container patterns (sidecars, init containers) |
| **Application Deployment** | Rollouts, rollbacks, Helm management, Deployment strategies (Recreate, RollingUpdate) |
| **Application Observability & Maintenance** | Probes (readiness, liveness), logging sidecars, resource monitoring |
| **Application Environment, Configuration & Security** | ConfigMaps, Secrets, ServiceAccounts, SecurityContexts, NetworkPolicies, resource requests/limits |
| **Services & Networking** | Services (ClusterIP, NodePort), Ingress, NetworkPolicies, DNS |
| **Storage** | PersistentVolumes, PersistentVolumeClaims, StorageClasses, volume mounts |

---

## Dojo Details

### Dojos 1-3: Shishin (Celestial Guardians)

The first three dojos are **original questions** created specifically for ckad-dojo. They feature the Shishin mythological guardians:

- **Dojo 1 - Suzaku** 🔥: The most comprehensive dojo with 21 questions + 1 preview question. Good starting point.
- **Dojo 2 - Byakko** 🐯: 20 questions with Greek mythology-themed namespaces.
- **Dojo 3 - Genbu** 🐢: 20 questions + 1 preview with Norse mythology-themed namespaces.

### Dojo 4: Kappa

**Dojo 4 - Kappa** 🐸 is adapted from [CKAD-Practice-Questions](https://github.com/aravind4799/CKAD-Practice-Questions) by [@aravind4799](https://github.com/aravind4799). It has 17 questions with water-themed namespaces.

### Dojo 5: Kirin

**Dojo 5 - Kirin** 🦌 features 20 original questions with ocean-themed namespaces.

### Dojos 6-9: Japanese Folklore Creatures

Dojos 6-9 are adapted from [CKAD-exercises](https://github.com/dgkanatsios/CKAD-exercises) by [@dgkanatsios](https://github.com/dgkanatsios):

- **Dojo 6 - Tengu** 👺: Mountain theme, 20 questions
- **Dojo 7 - Tanuki** 🦝: Forest theme, 20 questions
- **Dojo 8 - Inari** 🦊: Harvest theme, 20 questions
- **Dojo 9 - Ryujin** 🐲: Sea theme, 20 questions

---

## Recommended Progression

| Level | Recommendation |
|-------|----------------|
| **Beginner** | Start with **Dojo 1 (Suzaku)** — it includes a preview question to get familiar with the format |
| **Intermediate** | Work through **Dojos 2-5** — covers all major topics with increasing difficulty |
| **Advanced** | Complete **Dojos 6-9** — good for building speed and reinforcing topics |
| **Exam Ready** | Attempt any dojo under full exam conditions (120 min timer, no hints) |

### Tips for Practice

- Use `--no-hints` flag to hide hints for a more realistic experience
- Use `--no-pause` flag to prevent timer pausing
- After each session, review solutions: they are shown after scoring
- Re-run dojos you scored below 66% on until you consistently pass

---

## Dojo Quotes

| Dojo | Quote |
|------|-------|
| 🔥 Suzaku | *「朱雀は灰から蘇る」— Le phénix renaît de ses cendres* |
| 🐯 Byakko | *「白虎は正確に打つ」— Le tigre frappe avec précision* |
| 🐢 Genbu | *「玄武は世界を支える」— La tortue porte le monde* |
| 🐸 Kappa | *「河童は水を知る」— Le kappa connait les eaux* |
| 🦌 Kirin | *「麒麟は平和をもたらす」— Le kirin apporte la paix* |
| 👺 Tengu | *「天狗は山を守る」— Le tengu protège la montagne* |
| 🦝 Tanuki | *「狸は森に潜む」— Le tanuki se cache dans la forêt* |
| 🦊 Inari | *「稲荷は豊穣を祝う」— Inari célèbre l'abondance* |
| 🐲 Ryujin | *「龍神は波を操る」— Ryujin commande les vagues* |
