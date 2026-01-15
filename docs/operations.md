# operations.md – Exploitation Apache APISIX (POC Docker)

## 🎯 Objectif

Ce document décrit **les opérations courantes** pour exploiter Apache APISIX
dans le cadre du **POC Docker** :

- démarrage / arrêt
- logs
- santé des services
- gestion de la configuration
- opérations de debug
- bonnes pratiques d’exploitation

Il est destiné aux **exploitants / SRE / DevOps**.

---

## 🧱 Prérequis

- Docker / Docker Compose
- Accès à la VM hébergeant APISIX
- Accès à l’Admin API (clé admin)

---

## 🚀 Démarrage & arrêt

### Démarrer la stack
```bash
docker compose up -d
```

### Arrêter la stack
```bash
docker compose down
```

### Redémarrer uniquement APISIX
```bash
docker compose restart apisix
```

---

## 📦 Vérification des conteneurs

```bash
docker compose ps
```

États attendus :
- `apisix` : Up
- `etcd` : Up

---

## 🩺 Vérifications de santé

### Gateway (data-plane)
```bash
curl -I http://localhost:9080/
```

### Admin API
```bash
curl -I http://localhost:9180/
```

### Via reverse proxy (conditions réelles)
```bash
curl -I https://lab.romain-c.fr/
```

---

## 📜 Logs

### Logs APISIX
```bash
docker logs -f apisix
```

### Logs etcd
```bash
docker logs -f etcd
```

📌 Les logs APISIX incluent :
- erreurs de routage
- erreurs plugins
- problèmes backend (timeout, connexion)

---

## 🔧 Configuration APISIX

### Fichier `config.yaml`

Monté en volume :
```text
apisix_conf/config.yaml
```

Contient :
- ports d’écoute
- configuration Admin API
- connexion etcd
- logs

⚠️ Toute modification nécessite un **restart du conteneur APISIX**.

---

## 🧠 Configuration dynamique (etcd)

Les éléments suivants sont **dynamiques** (sans restart) :
- routes
- upstreams
- consumers
- plugins
- certificats

Ils sont gérés via :
- Admin API
- Dashboard

---

## 🔑 Gestion de la clé Admin

Exemple d’appel Admin API :
```bash
curl http://localhost:9180/apisix/admin/routes   -H "X-API-KEY: <ADMIN_KEY>"
```

Bonnes pratiques :
- ne jamais exposer la clé publiquement
- rotation régulière
- stockage hors repo

---

## 🔁 Reload / mise à jour

### Mise à jour d’une route
```bash
curl -X PATCH http://localhost:9180/apisix/admin/routes/200   -H "X-API-KEY: <ADMIN_KEY>"   -H "Content-Type: application/json"   -d '{ ... }'
```

👉 Aucun reload Nginx / restart APISIX n’est nécessaire.

---

## 🧪 Debug courant

### Route ne matche pas
- vérifier l’URI
- vérifier le Host (`hosts`)
- vérifier les méthodes HTTP

### Erreur 401 / 403
- plugin auth actif ?
- consumer existant ?
- clé envoyée correctement ?

### Erreur 429
- quota dépassé
- vérifier `limit-count`

### Backend unreachable
- tester depuis la VM :
```bash
curl http://<backend>
```

---

## ⚡ Performance

### Test rapide local
```bash
curl -o /dev/null -sS -w "total=%{time_total}s
"   http://localhost:9080/bench/get
```

Overhead attendu :
- ~1 ms vers backend local

---

## 🔐 Sécurité opérationnelle (rappel)

- Admin API **jamais exposée directement**
- Accès via VPN / IP allowlist / basic-auth
- TLS terminé au reverse proxy
- Séparer trafic client / admin

---

## 📊 Dashboard

Accès :
```
https://admin.lab.romain-c.fr/ui/
```

Utilisation :
- visualisation routes / upstreams
- création rapide en POC
- debug visuel

⚠️ Le dashboard ne remplace pas une gestion CI/CD.

---

## 🧹 Nettoyage

### Supprimer une route
```bash
curl -X DELETE http://localhost:9180/apisix/admin/routes/200   -H "X-API-KEY: <ADMIN_KEY>"
```

### Supprimer un consumer
```bash
curl -X DELETE http://localhost:9180/apisix/admin/consumers/weather-user   -H "X-API-KEY: <ADMIN_KEY>"
```

---

## ✅ Checklist exploitation

- [ ] Services up
- [ ] Admin API protégée
- [ ] Routes testées
- [ ] Logs OK
- [ ] Backends joignables
- [ ] Quotas fonctionnels

---

## ➡️ Prochaine documentation

- `security.md` – bonnes pratiques sécurité
- `observability.md` – métriques & monitoring
- `migration-kong.md` – équivalences Kong → APISIX
