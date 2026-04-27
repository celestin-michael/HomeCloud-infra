# ⚙️ HomeCloud — Infrastructure

## 🎯 Objectif

Ce repository contient tout le code permettant de déployer et maintenir l’infrastructure HomeCloud :

* configuration système
* automatisation
* Kubernetes
* réseau

---

## 📂 Structure

* `ansible/` → automatisation
* `scripts/` → scripts d’installation
* `k8s/` → ressources Kubernetes
* `network/` → configuration réseau
* `monitoring/` → supervision
* `security/` → sécurité

---

## 🔁 Workflow

1. Créer une branche `feature/*`
2. Implémenter la modification
3. Tester dans `homecloud-sandbox`
4. Ouvrir une PR vers `dev`
5. Validation
6. Merge vers `main`

---

## 🧪 Tests

⚠️ Toute modification doit être testée dans le repo `homecloud-sandbox` avant merge.

---

## 🔐 Sécurité

* repository privé recommandé
* ne jamais exposer de secrets
* utiliser variables d’environnement

---

## 🔗 Références

Voir :
👉 repo `homecloud-docs` pour architecture et backlog
