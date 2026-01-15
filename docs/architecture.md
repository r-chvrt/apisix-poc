# Architecture Apache APISIX – POC Docker

## 🎯 Objectif de ce document

Ce document explique **l’architecture d’Apache APISIX**, son rôle dans le système,
les composants impliqués (**APISIX, etcd**), et la façon dont les requêtes
circulent entre le client et les backends.

Il est volontairement :
- pédagogique
- orienté exploitation / architecture
- indépendant de Kubernetes (Docker first)

---

## 🧩 Vue d’ensemble

![Architecture APISIX](./diagrams/apisix-architecture.png)

APISIX est le **point d’entrée unique** vers l’ensemble des APIs.

---

## 🧠 Rôle d’Apache APISIX

Apache APISIX est une **API Gateway open‑source** basée sur **Nginx + Lua (OpenResty)**.

Il permet de :
- centraliser l’exposition des APIs
- sécuriser les accès
- appliquer des politiques (auth, quotas, rate‑limit)
- router dynamiquement vers différents backends
- observer le trafic

---

## 🧱 Composants de l’architecture


### 1️⃣ Apache APISIX (Gateway)

APISIX est le composant central.

Fonctions principales :
- Reverse proxy HTTP / HTTPS
- Routage par URI / méthode / header
- Authentification (key-auth, basic-auth, OIDC…)
- Rate limiting / quotas
- Load‑balancing
- Réécriture d’URL
- Plugins dynamiques

Ports utilisés dans le POC :
- **9080** : trafic applicatif (clients)
- **9180** : interface d’administration (Admin API + UI)

⚠️ En production, le port 9180 ne doit **jamais** être exposé publiquement.

---

### 2️⃣ etcd (stockage de configuration)

**etcd** est une base de données clé‑valeur distribuée.

Dans APISIX, etcd sert à :
- stocker les **routes**
- stocker les **upstreams**
- stocker les **consumers**
- stocker les **plugins**
- stocker les **certificats**

📌 **Important :**
- etcd ne contient **aucune donnée métier**
- uniquement de la **configuration dynamique**

#### Pourquoi APISIX utilise etcd ?

- Configuration **centralisée**
- Mise à jour **à chaud** (sans redémarrage)
- Cohérence entre plusieurs instances APISIX
- Très utilisé dans l’écosystème Kubernetes

Sans etcd, APISIX ne peut pas fonctionner en mode dynamique.

---

### 3️⃣ Dashboard / Admin API

Dans ce POC :
- le **Dashboard est exposé via le port 9180**
- il s’appuie sur l’Admin API d’APISIX

Fonctions :
- créer / modifier routes
- gérer upstreams
- gérer consumers
- tester la configuration
- visualiser l’état de la gateway

📌 Le Dashboard est un **outil de confort**, pas une dépendance critique :
- toute action est faisable via `curl` / API REST
- utile pour POC, démo, debug

---

## 🔁 Flux de requête détaillé

### Étape 1 – Appel client

```
GET /weather
Host: api.example.com
apikey: xxxx
```

Le client appelle **APISIX**, pas directement le backend.

---

### Étape 2 – Matching de route

APISIX :
- compare l’URI (`/weather`)
- sélectionne la **route correspondante**
- identifie l’upstream associé

---

### Étape 3 – Exécution des plugins

Les plugins sont exécutés **avant** l’appel backend :

- key-auth → identification du consumer
- limit-count → vérification du quota
- proxy-rewrite → réécriture de l’URI

Si un plugin échoue :
- la requête est rejetée immédiatement
- le backend n’est jamais appelé

---

### Étape 4 – Appel du backend

APISIX :
- choisit un backend (load‑balancing)
- ouvre ou réutilise une connexion (keepalive)
- transmet la requête

---

### Étape 5 – Réponse au client

La réponse backend :
- est renvoyée telle quelle
- ou modifiée par des plugins (headers, cache…)

---

## 🧩 Concepts clés APISIX

### Route
Définit :
- comment reconnaître une requête entrante
- quels plugins appliquer
- vers quel upstream router

---

### Upstream
Définit :
- un ou plusieurs backends
- la stratégie de load‑balancing
- les paramètres réseau (timeout, keepalive…)

---

### Consumer
Représente :
- un client applicatif
- une application
- un partenaire externe

Un consumer peut avoir :
- une API key
- des quotas dédiés
- des règles spécifiques

---

### Plugin
Brique fonctionnelle :
- auth
- sécurité
- trafic
- transformation
- observabilité

Les plugins sont :
- activés par route / service / consumer
- exécutés dans un ordre précis
- dynamiques (pas de reload)

---

## ⚡ Performance & scalabilité

- Overhead APISIX mesuré : **~1 ms**
- Connexions backend réutilisées (keepalive)
- Très forte capacité de montée en charge

Scalabilité horizontale :
- plusieurs APISIX
- tous connectés au même etcd

---

## 🔐 Séparation des responsabilités

| Composant | Rôle |
|---------|------|
| APISIX | Entrée réseau + politiques |
| etcd | Stockage config |
| Backend | Métier |
| Client | Consommation API |

---

## ✅ Points clés à retenir

- APISIX est **stateless**
- etcd est **critique**
- aucune config n’est codée en dur
- tout est modifiable à chaud
- architecture prête pour Kubernetes / OpenShift

---

## ➡️ Prochaine documentation recommandée

- `operations.md` – exploitation quotidienne
- `security.md` – bonnes pratiques sécurité
- `migration-kong.md` – équivalences Kong → APISIX
