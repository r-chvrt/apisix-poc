# Apache APISIX – POC GitOps (Standalone & Distributed)

## 🎯 Objectif du projet

Ce repository fournit un **POC Apache APISIX** destiné à évaluer un remplacement de **Kong OSS DB-less**,
en conservant **le même modèle d’exploitation GitOps** :

- configuration déclarative versionnée dans Git
- déploiement via ConfigMap
- compatible Docker, OpenShift, HPA

Le POC couvre **deux modes de fonctionnement APISIX** :
- **Standalone (DB-less)** ✅ *mode principal du POC*
- **Distribué avec etcd** (mode dynamique, option future)

---

## 🧠 Pourquoi Apache APISIX ?

Apache APISIX est une **API Gateway open-source** performante, basée sur **Nginx + OpenResty**,
capable de remplacer Kong OSS tout en offrant :

- Authentification (key-auth, basic-auth, OIDC…)
- Rate limiting / quotas par consumer
- Routage avancé
- Très bonnes performances (~1 ms d’overhead)
- Excellente compatibilité Kubernetes / OpenShift

---

## 🧱 Architecture générale

```
Client
  |
  v
Reverse Proxy (NGINX / Route OpenShift)
  |
  v
Apache APISIX
  |
  v
Backends (LAN / externes)
```

📌 Voir la documentation détaillée :  
➡️ **[Architecture](docs/architecture.md)**

---

## 🚦 Les deux modes APISIX

### 1️⃣ Mode Standalone (DB-less / GitOps) – ⭐ Recommandé pour ce POC

Mode équivalent au **Kong DB-less**.

**Principe**
- La configuration APISIX est définie dans un fichier YAML
- Le fichier est monté via **ConfigMap**
- Tous les pods APISIX ont **exactement la même configuration**
- Git est la **source de vérité**

**Avantages**
- Historisation complète de la configuration
- Rollback simple via Git
- Pas de dépendance à etcd 
- Très proche du fonctionnement Kong actuel

**Contraintes**
- Pas de modification dynamique à chaud
- Toute modification implique un rollout (redéploiement)

📘 Documentation dédiée :  
➡️ **[Mode Standalone (GitOps / DB-less)](docs/standalone.md)**

---

### 2️⃣ Mode Distribué avec etcd (dynamique)

Mode “classique” APISIX pour les environnements dynamiques.

**Principe**
- APISIX est stateless et scale horizontalement
- La configuration (routes, consumers, plugins…) est stockée dans **etcd**
- Les modifications sont appliquées à chaud via :
  - Admin API
  - Dashboard
  - CRDs Kubernetes

**Avantages**
- Configuration dynamique
- UI d’administration
- Adapté aux environnements multi-équipes

**Contraintes**
- etcd devient un composant critique
- Risque de dérive si l’admin est utilisée sans GitOps
- Modèle différent de Kong DB-less

📌 Ce mode n’est **pas le focus du POC**, mais reste une **option d’évolution**.

---

## 📘 Documentation

- 📐 **[Architecture](docs/architecture.md)**  
  Vue d’ensemble, rôles des composants, flux de requêtes

- 🛠 **[Exploitation](docs/operations.md)**  
  Démarrage, logs, debug, bonnes pratiques ops

- 📦 **[Mode Standalone (GitOps)](docs/standalone.md)**  
  Création d’APIs, consumers, quotas en DB-less

---

## 📁 Structure du repository

```text
.
├── README.md
├── docker-compose.yml
├── apisix_conf/
│   ├── config.yaml
│   └── apisix-standalone.yaml
└── docs/
    ├── architecture.md
    ├── operations.md
    ├── standalone.md
    └── diagrams/
        └── apisix-architecture.png
```

---

## 🚀 Démarrage rapide (Docker)

```bash
docker compose up -d
```

Accès :
- API Gateway : https://api.lab.romain-c.fr

---

## 🔐 Sécurité (rappel important)

- En mode Standalone :
  - Admin API désactivée
  - Aucune modification runtime possible
- En mode etcd :
  - Admin API **jamais exposée publiquement**
  - Accès restreint (IP / VPN / mTLS)

---

## 🏁 Conclusion

Ce POC démontre qu’**Apache APISIX peut remplacer Kong OSS**
tout en conservant :

- le modèle DB-less / GitOps
- l’historisation de la configuration
- la compatibilité OpenShift + HPA
- des performances élevées

👉 La bascule vers un mode dynamique avec etcd reste possible
ultérieurement **sans refonte complète**.

---

## ➡️ Prochaines étapes possibles

- Déploiement OpenShift (Deployment / ConfigMap / HPA)
- Migration automatisée Kong DB-less → APISIX Standalone
- Étude d’un mode GitOps + etcd (CRDs)
- Observabilité (Prometheus / Grafana)

## 🔗 Liens & ressources

- 🌐 **Site officiel Apache APISIX**  
  https://apisix.apache.org/

- 📦 **GitHub Apache APISIX**  
  https://github.com/apache/apisix

- 📦 **GitHub Apache APISIX Docker**  
  https://github.com/apache/apisix-docker

- 📘 **Documentation officielle**  
  https://apisix.apache.org/docs/apisix/getting-started/README/

- 📘 **Migrate from Kong**
  
  https://apisix.apache.org/blog/2021/08/05/kong-to-apisix/

- 🐳 **Images Docker APISIX**  
  https://hub.docker.com/r/apache/apisix


---