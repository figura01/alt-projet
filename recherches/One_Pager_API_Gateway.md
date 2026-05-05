# One-Pager Technique — API Gateway

**Projet :** Plateforme de gamification administrative · **Auteur :** Laurent Vuillaume · **Date :** 5 mai 2026

---

## 1. Rôle dans l'architecture

Unique point d'entrée des requêtes clients vers les microservices : **authentification, *rate limiting*, terminaison TLS, journalisation, *routing*, *circuit breaking***. Bénéfices : un seul périmètre à durcir pour la conformité **RGS**, observabilité unifiée, services métier maintenus *fins* (pas de logique transverse).

![Positionnement de l'API Gateway dans la chaîne](api_gateway_diagram.png){ width=100% }

## 2. Choix de la solution

| Solution | Type | Avantages | Limites | Verdict |
|----------|------|-----------|---------|:-------:|
| **Kong Gateway (OSS)** | OSS · K8s natif | Plugins riches (OIDC, rate-limit, JWT), CRD K8s, communauté forte | Courbe d'apprentissage moyenne | **Recommandé** |
| **Traefik** | OSS · K8s natif | Configuration déclarative simple | Moins de plugins | Alternative équipe junior |
| **Spring Cloud Gateway** | Framework Java | Contrôle total du code | Maintenance interne lourde | Si stack JVM |
| **AWS / Azure / GCP API GW** | Cloud managé | Zéro maintenance | Incompatible souveraineté SecNumCloud | Écarté |

## 3. Séquencement de mise en place

- **S1 — Fondations** : Kong DB-less sur K8s · TLS 1.3 · *health checks* · logs JSON vers ELK/Loki → routing simple vers Auth Service.
- **S2 — Sécurité** : OIDC FranceConnect · rate-limiting · CORS · headers (HSTS, CSP) · WAF → Gateway production-ready.
- **S3 — Observabilité** : Prometheus · OpenTelemetry · *circuit breaker* · retries · mode dégradé → Gateway résilient.

## 4. Configurations clés & pièges à éviter

**Must-have :** OIDC FranceConnect (token validé, jamais stocké en backend) · *rate limiting* différencié (≈ 30 req/min écriture, ≈ 200 lecture) · journalisation RGS (anonymisée, rétention ≥ 1 an) · TLS 1.3 strict (suites ANSSI) · mode dégradé (jamais de 500 brut).

**À éviter :** ❶ logique métier dans le Gateway (règles métier → services) · ❷ sous-dimensionnement (100 k users → HA ≥ 3 réplicas + HPA) · ❸ secrets non gérés (Vault / K8s Secrets chiffrés, rotation auto) · ❹ *health checks* absents (liveness/readiness obligatoires).

## 5. Effort estimé MVP

**~30 j/h** (≈ 6 semaines · 1 ETP) — mise en place 8-12 j · OIDC FranceConnect 5-8 j · observabilité 5-7 j · *hardening* sécurité 8-10 j. *Document complémentaire à la Note de Cadrage.*
