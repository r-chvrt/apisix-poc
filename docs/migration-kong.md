# Migration Kong OSS → Apache APISIX

## 🎯 Objectif

Ce document décrit une **stratégie de migration de Kong OSS (DB-less)** vers
**Apache APISIX**, en conservant :

- une approche **déclarative / GitOps**
- une configuration versionnée
- une compatibilité Docker / OpenShift / HPA

Il s’appuie sur la documentation officielle APISIX et sur un **retour d’expérience orienté entreprise**.

Référence principale :  
https://apisix.apache.org/blog/2021/08/05/kong-to-apisix/

---

## 🧠 Différence de philosophie

### Kong OSS (DB-less)
- Configuration centralisée dans un `kong.yml`
- Montée via ConfigMap
- Kong lit la config au démarrage
- Pas de datastore externe

### Apache APISIX
- Deux modes possibles :
  - **Standalone** (équivalent DB-less Kong)
  - **Distribué avec etcd** (dynamique)
- Plugins plus modulaires
- Très orienté performance et cloud-native

👉 Pour une migration douce depuis Kong OSS DB-less, **le mode Standalone APISIX est recommandé**.

---

## 🗺 Mapping des concepts

| Kong OSS | Apache APISIX | Commentaire |
|-------|---------------|------------|
| Service | Upstream | Backend(s) + load-balancing |
| Route | Route | Mapping direct |
| Consumer | Consumer | Identique |
| Plugin | Plugin | Nom et config parfois différents |
| kong.yml | apisix-standalone.yaml | Déclaratif GitOps |
| DB-less | Standalone mode | Équivalent fonctionnel |

---

## 🔄 Migration étape par étape

### Étape 1 – Identifier les éléments Kong

Dans `kong.yml`, on retrouve généralement :
- services
- routes
- consumers
- plugins (auth, rate-limit, etc.)

---

### Étape 2 – Migrer les services → upstreams

#### Kong (exemple)
```yaml
services:
  - name: cloudflare-service
    url: https://cloudflare.com
```

#### APISIX
```yaml
upstreams:
  - id: cloudflare-upstream
    type: roundrobin
    scheme: https
    pass_host: node
    nodes:
      "cloudflare.com:443": 1
```

---

### Étape 3 – Migrer les routes

#### Kong
```yaml
routes:
  - name: cloudflare-route
    service: cloudflare-service
    paths:
      - /cf
```

#### APISIX
```yaml
routes:
  - id: cloudflare-route
    uri: /cf
    upstream_id: cloudflare-upstream
```

---

### Étape 4 – Migrer les consumers

#### Kong
```yaml
consumers:
  - username: cloudflare-user
```

#### APISIX
```yaml
consumers:
  - username: cloudflare-user
```

---

### Étape 5 – Migrer l’authentification (key-auth)

#### Kong
```yaml
plugins:
  - name: key-auth
```

Consumer :
```yaml
keyauth_credentials:
  - consumer: cloudflare-user
    key: my-key
```

#### APISIX
```yaml
consumers:
  - username: cloudflare-user
    plugins:
      key-auth:
        key: my-key
```

Route :
```yaml
plugins:
  key-auth: {}
```

---

### Étape 6 – Migrer le rate limiting / quotas

#### Kong
```yaml
plugins:
  - name: rate-limiting
    config:
      minute: 10
      policy: local
```

#### APISIX
```yaml
plugins:
  limit-count:
    count: 10
    time_window: 60
    rejected_code: 429
    key_type: var
    key: consumer_name
```

👉 APISIX permet un contrôle plus fin (par consumer, route, groupe).

---

## 🧪 Validation post-migration

Checklist recommandée :

- [ ] Toutes les routes répondent
- [ ] Auth fonctionnelle
- [ ] Quotas respectés
- [ ] Réponses backend correctes
- [ ] Performance équivalente ou meilleure
- [ ] Rollback possible via Git

---

## ⚠️ Points d’attention

- Les plugins n’ont pas toujours le **même nom**
- Certaines options Kong n’ont pas d’équivalent 1:1
- Les IDs APISIX doivent être **uniques et stables**
- En standalone : toute modification implique un rollout

---

## 🏁 Conclusion

Apache APISIX permet une **migration progressive et maîtrisée**
depuis Kong OSS DB-less :

- sans changer le modèle GitOps
- avec des performances équivalentes voire supérieures
- avec une trajectoire claire vers un mode dynamique si nécessaire

👉 La migration peut se faire **service par service**, sans big-bang.

---

## ➡️ Prochaines étapes possibles

- Script de conversion `kong.yml → apisix-standalone.yaml`
- Tests automatisés post-migration
- Étude du mode distribué avec etcd
