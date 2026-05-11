# ⛽ Station Service

> Système de gestion du carburant et de la maintenance — Application Web Progressive (PWA)

![Version](https://img.shields.io/badge/version-3.0-blue)
![PWA](https://img.shields.io/badge/PWA-ready-green)
![Netlify](https://img.shields.io/badge/deploy-netlify-00C7B7)

---

## 📱 Fonctionnalités

| Module | Description |
|--------|-------------|
| ⛽ Ravitaillement | Enregistrer les pleins de carburant |
| 🔧 Vidange & Filtres | Suivi des vidanges et changements de filtres |
| 🛢 Stocks | Gestion des cuves et des consommables |
| 📋 Historique | Journal complet des opérations |
| 🚗 Véhicules | Registre des véhicules |
| 📊 Rapports | Rapport mensuel PDF (6 sections) |
| 👥 Utilisateurs | 3 rôles : Superviseur / Agent / Observateur |
| 🔔 Notifications | Alertes stock bas et vidanges dues |

---

## 🚀 Déploiement

Ce projet est déployé automatiquement sur **Netlify** à chaque push sur la branche `main`.

### Branches

| Branche | Rôle | Auto-deploy |
|---------|------|-------------|
| `main` | Production — ce que voient les utilisateurs | ✅ Oui |
| `dev` | Développement — tests et nouvelles fonctionnalités | ❌ Non |

---

## 📁 Structure des fichiers

```
station-service/
├── index.html          # Structure HTML de l'application
├── style.css           # Styles + Responsive (mobile/tablette/desktop)
├── app.js              # Logique métier + données
├── service-worker.js   # Cache offline + PWA
├── manifest.json       # Configuration PWA
├── netlify.toml        # Configuration Netlify
└── icons/
    ├── icon-72.png
    ├── icon-96.png
    ├── icon-128.png
    ├── icon-144.png
    ├── icon-152.png
    ├── icon-192.png
    ├── icon-384.png
    ├── icon-512.png
    └── icon.svg
```

---

## 🔧 Modifier le code

### Méthode rapide (dans le navigateur)
1. Ouvre ce dépôt sur GitHub
2. Appuie sur la touche **`.`** (point)
3. VS Code s'ouvre dans le navigateur
4. Modifie → Sauvegarde → Commit

### Méthode locale
```bash
# Cloner le projet
git clone https://github.com/TON-USERNAME/station-service.git
cd station-service

# Créer une branche de travail
git checkout dev

# Faire les modifications...

# Sauvegarder
git add .
git commit -m "✅ Description claire du changement"
git push origin dev

# Quand c'est prêt → fusionner dans main
git checkout main
git merge dev
git push origin main
```

---

## ✍️ Convention des commits

Utilise toujours un préfixe clair :

| Préfixe | Usage |
|---------|-------|
| `✅` | Nouvelle fonctionnalité |
| `🐛` | Correction de bug |
| `🎨` | Changement de design |
| `📝` | Modification de texte/traduction |
| `🔧` | Configuration |
| `⚡` | Amélioration performance |
| `🗑️` | Suppression de code |

**Exemples :**
```
✅ Ajout du filtre par date dans l'historique
🐛 Correction calcul stock huile après vidange
🎨 Amélioration affichage mobile du tableau
📝 Traduction arabe du rapport PDF
```

---

## 👥 Comptes par défaut

| Identifiant | Mot de passe | Rôle |
|-------------|--------------|------|
| `admin` | `admin123` | 🛡 Superviseur |
| `fuel.agent` | `fuel123` | ⛽ Agent Station |
| `superviseur` | `sup456` | 🛡 Superviseur |
| `observateur` | `obs789` | 👁 Observateur |

> ⚠️ **Important :** Changer les mots de passe avant la mise en production.

---

## 📊 Rapport PDF mensuel

Le rapport comprend **6 sections** :
1. Récapitulatif carburant
2. Détail par véhicule
3. Détail de toutes les opérations
4. État des stocks carburant
5. Véhicules ayant subi une vidange + filtre
6. Stock huiles & filtres

---

## 🗺️ Roadmap

- [ ] 🔥 Intégration Firebase (base de données en ligne)
- [ ] 📲 Notifications push
- [ ] 📊 Graphiques avancés
- [ ] 🖨️ Impression bon de ravitaillement
- [ ] 🔐 Authentification Firebase Auth

---

## 📄 Licence

Usage interne — Tous droits réservés.
