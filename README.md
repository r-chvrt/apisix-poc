# POC Apache APISIX – API Gateway (Docker)

## 🎯 Objectif

Ce document décrit un **POC minimal Apache APISIX** déployé avec **Docker Compose**, incluant :

- APISIX Gateway
- etcd
- APISIX Dashboard
- Création d’une API (route) exposée
- Création d’un consumer
- Authentification par **API Key**
- Quota / rate‑limit par consumer
- Tests de performance (backend local vs externe)

---

## 🧱 Architecture

```
Client
  |
  v
APISIX (9080)
  |
  +--> Backend local (httpbin)
  |
  +--> Backend externe 
```

APISIX agit comme **reverse proxy + API Gateway**.
L’overhead mesuré est ~ **1 ms** vers un backend local.

---

## 🚀 Démarrage du POC

```bash
docker compose up -d
```

Ports exposés :

| Service | Port |
|------|------|
| APISIX Gateway | 9080 |
| APISIX Admin API | 9180 |
| etcd | 2379 |

---

## 🔑 Clé Admin APISIX

Dans ce POC, la clé Admin est la clé par défaut :

```
X-API-KEY: edd1c9f034335f136f87ad84b625c8f1
```

⚠️ **POC uniquement** — en production, restreindre par IP / mTLS.

---

## 🌐 Création d’une API (exemple Cloudflare)

### 1️⃣ Créer un upstream HTTPS

```bash
curl -X PUT http://localhost:9180/apisix/admin/upstreams/200   -H "X-API-KEY: edd1c9f034335f136f87ad84b625c8f1"   -H "Content-Type: application/json"   -d '{
    "type": "roundrobin",
    "scheme": "https",
    "nodes": {
      "cloudflare.com:443": 1
    },
    "pass_host": "node",
    "keepalive_pool": {
      "size": 128,
      "idle_timeout": 60,
      "requests": 1000
    }
  }'
```

### 2️⃣ Créer une route `/cf`

```bash
curl -X PUT http://localhost:9180/apisix/admin/routes/200   -H "X-API-KEY: edd1c9f034335f136f87ad84b625c8f1"   -H "Content-Type: application/json"   -d '{
    "uri": "/cf",
    "methods": ["GET"],
    "upstream_id": 200,
    "plugins": {
      "proxy-rewrite": {
        "uri": "/cdn-cgi/trace"
      }
    }
  }'
```

### 3️⃣ Test

```bash
curl http://localhost:9080/cf
```

---

## 👤 Création d’un consumer (API Key)

```bash
curl -X PUT http://localhost:9180/apisix/admin/consumers/weather-user   -H "X-API-KEY: edd1c9f034335f136f87ad84b625c8f1"   -H "Content-Type: application/json"   -d '{
    "username": "api-user",
    "plugins": {
      "key-auth": {
        "key": "api-key-123"
      }
    }
  }'
```

---

## 🔐 Sécuriser l’API avec API Key + quota

```bash
curl -X PATCH http://localhost:9180/apisix/admin/routes/200   -H "X-API-KEY: edd1c9f034335f136f87ad84b625c8f1"   -H "Content-Type: application/json"   -d '{
    "plugins": {
      "key-auth": {},
      "limit-count": {
        "count": 10,
        "time_window": 60,
        "rejected_code": 429,
        "key_type": "var",
        "key": "consumer_name"
      }
    }
  }'
```

### Test avec clé API

```bash
curl http://localhost:9080/cf   -H "apikey: api-key-123"
```

Après 10 requêtes / minute → **HTTP 429**.

---

## ⚡ Benchmark de performance

### Backend local (référence)

```bash
curl -o /dev/null -sS -w "local=%{time_total}s
"   http://localhost:9080/bench/get
```

Résultat typique :
```
local=0.001s
```

### Backend externe

```bash
curl -o /dev/null -sS -w "external=%{time_total}s
"   http://localhost:9080/cf
```

La latence externe est dominée par :
- DNS
- TLS
- Réseau Internet

👉 **APISIX n’est pas le goulot**.

---

## 📊 Dashboard APISIX

Disponible sur :

```
http://localhost:9180
```

Fonctionnalités :
- Visualisation routes / upstreams / consumers
- Modification de la config sans curl
- Utile pour POC & démo

---

## ✅ Conclusion

- APISIX remplace efficacement Kong OSS
- Overhead quasi nul (~1 ms)
- Auth, quota et routing déclaratifs
- Compatible Docker, Kubernetes, OpenShift
- Dashboard disponible

---

## 📎 Prochaines étapes possibles

- Déploiement Kubernetes / OpenShift (CRD APISIX)
- mTLS vers backend
- Prometheus / Grafana
- Quotas par service (group)
- Migration depuis Kong

---
