# Apache APISIX – Mode Standalone (GitOps / DB-less)

## 🎯 Objectif

Ce document décrit **le mode Standalone d’Apache APISIX**, équivalent fonctionnel
au **mode DB-less de Kong**, avec une configuration :

- déclarative
- versionnée dans Git
- montée via ConfigMap
- identique sur tous les pods (HPA-friendly)

👉 **Git est la source de vérité**.  
👉 Aucune dépendance à etcd en runtime.

---

## 🧠 Principe du mode Standalone

En mode Standalone :

- APISIX **ne lit pas la configuration depuis etcd**
- APISIX **charge un fichier YAML/JSON** au démarrage
- Toute modification de configuration implique :
  - une mise à jour du fichier
  - un redéploiement (rollout)

📌 C’est exactement le même paradigme que :
- Kong DB-less
- NGINX + ConfigMap
- GitOps strict (ArgoCD / Flux)

---

## 🧱 Architecture (Standalone)

```
Client
  |
  v
Reverse Proxy (TLS)
  |
  v
APISIX Pods (HPA)
  |
  v
Backends (LAN / externes)
```

- Tous les pods APISIX montent **la même ConfigMap**
- Aucun état partagé
- Scaling horizontal simple et sûr

---

## 📁 Fichiers impliqués

### 1️⃣ `config.yaml` (statique APISIX)

Fichier de démarrage APISIX.

Rôle :
- ports d’écoute
- mode standalone
- chemin du fichier déclaratif

Exemple :

```yaml
apisix:
  node_listen: 9080
  enable_admin: false
  config_center: yaml

  router:
    http: radixtree_uri
    ssl: radixtree_sni

  deployment:
    role: traditional
    role_traditional:
      config_provider: yaml
      config_yaml:
        path: /usr/local/apisix/conf/apisix-standalone.yaml
```

---

### 2️⃣ `apisix-standalone.yaml` (config déclarative)

C’est **le cœur du système**.  
Il contient :

- routes
- upstreams
- consumers
- plugins

---

## 🌐 Exemple complet : création d’une API

### Cas d’usage
- Exposer `/cf`
- Proxy vers Cloudflare
- Authentification par API key
- Quota par consumer

---

### Upstream

```yaml
upstreams:
  - id: 200
    type: roundrobin
    scheme: https
    pass_host: node
    nodes:
      "cloudflare.com:443": 1
    keepalive_pool:
      size: 128
      idle_timeout: 60
      requests: 1000
```

---

### Consumer

```yaml
consumers:
  - username: api-user
    plugins:
      key-auth:
        key: api-key-123
```

---

### Route

```yaml
routes:
  - id: 200
    uri: /cf
    methods: ["GET"]
    upstream_id: 200
    plugins:
      proxy-rewrite:
        uri: /cdn-cgi/trace
      key-auth: {}
      limit-count:
        count: 10
        time_window: 60
        rejected_code: 429
        key_type: var
        key: consumer_name
```

---

## 🔁 Cycle de vie d’une modification

1. Modification du fichier `apisix-standalone.yaml`
2. Commit + PR + review
3. Déploiement de la ConfigMap
4. Rollout des pods APISIX
5. Nouvelle configuration active

---

## 🧪 Tests

```bash
curl https://lab.example.fr/cf   -H "apikey: api-key-123"
```

Après dépassement du quota :
```text
HTTP/1.1 429 Too Many Requests
```

---

## ⚡ Performance

- Overhead APISIX : ~1 ms
- Aucune dépendance réseau interne (pas d’etcd)
- Très bon comportement avec HPA

---

## 🔐 Sécurité

Bonnes pratiques en standalone :

- Admin API désactivée
- Aucune modification runtime possible
- Accès uniquement via Git
- Rollback simple via Git

---

## 🔄 Comparaison avec le mode etcd

| Aspect | Standalone | etcd |
|-----|-----------|------|
| GitOps strict | ✅ | ⚠️ |
| Modifs à chaud | ❌ | ✅ |
| Admin UI | ❌ | ✅ |
| Simplicité | ✅ | ❌ |
| Drift possible | ❌ | ✅ |

---

## 🏁 Conclusion

Le mode Standalone est idéal pour :

- POC entreprise
- Migration douce depuis Kong DB-less
- Environnements strictement GitOps
- OpenShift + HPA

➡️ La bascule vers etcd reste possible ultérieurement **sans refonte complète**.

---
