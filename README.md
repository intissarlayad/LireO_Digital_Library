<div align="center">

  <h1> LireO </h1>
  <p><strong>Système de Gestion de Bibliothèque Universitaire — Full Stack</strong></p>

  <p>
    <img src="https://img.shields.io/badge/PHP-7.4+-777BB4?style=flat-square&logo=php&logoColor=white" />
    <img src="https://img.shields.io/badge/MySQL-5.7+-4479A1?style=flat-square&logo=mysql&logoColor=white" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-3.x-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" />
    <img src="https://img.shields.io/badge/Apache-2.4+-CA2136?style=flat-square&logo=apache&logoColor=white" />
    <img src="https://img.shields.io/badge/Version-1.0.0-28a745?style=flat-square" />
    <img src="https://img.shields.io/badge/License-Open_Source-blue?style=flat-square" />
    <img src="https://img.shields.io/badge/Status-✅_Complet-success?style=flat-square" />
  </p>

  <p>
    <em>Application web complète pour la gestion intelligente d'une bibliothèque universitaire — prêts, réservations, catalogue et administration en un seul endroit.</em>
  </p>

  <p>
    <b>Fichiers PHP :</b> 22 &nbsp;•&nbsp; <b>Tables BD :</b> 10 &nbsp;•&nbsp; <b>API Endpoints :</b> 8+ &nbsp;•&nbsp; <b>Lignes de code :</b> ~3 500+
  </p>

</div>

---

## 📋 Table des Matières

1. [Vue d'ensemble](#-vue-densemble)
2. [Fonctionnalités](#-fonctionnalités)
3. [Architecture](#-architecture-du-projet)
4. [Base de Données](#-base-de-données)
5. [Sécurité](#-sécurité)
6. [Installation](#-installation-rapide)
7. [Utilisation](#-utilisation)
8. [Technologies](#-technologies-utilisées)
9. [Dépannage](#-dépannage)
10. [Roadmap](#-roadmap)

---

## 🎯 Vue d'ensemble

Les bibliothèques universitaires souffrent souvent d'une gestion manuelle fastidieuse : fichiers Excel statiques, suivi des prêts sur papier, et aucune visibilité en temps réel sur le catalogue.

**MaBibliothèque** est une application web production-ready qui digitalise entièrement la gestion d'une bibliothèque universitaire. Elle expose une interface dédiée pour les administrateurs (CRUD complet, tableau de bord statistique, gestion des prolongations) et un espace étudiant intuitif (recherche, emprunt, réservation, historique), le tout sécurisé par un système d'authentification robuste basé sur BCRYPT et PDO.

---

## ✨ Fonctionnalités

### 🔐 Authentification & Contrôle d'accès
- Connexion sécurisée avec hachage **BCRYPT**
- Gestion de sessions PHP sécurisées
- **RBAC** — Contrôle d'accès basé sur les rôles (Admin / Étudiant)
- Workflow d'activation de compte étudiant par l'admin

### 👨‍💼 Espace Administrateur
| Fonctionnalité | Détail |
|---|---|
| **Tableau de bord** | Statistiques en temps réel (livres, prêts, étudiants) |
| **Gestion étudiants** | Créer, modifier, supprimer, activer les comptes |
| **Gestion livres** | CRUD complet + gestion des catégories |
| **Gestion prêts** | Enregistrement des retours |
| **Prolongations** | Approuver ou refuser les demandes |

### 🧑‍🎓 Espace Étudiant
| Fonctionnalité | Détail |
|---|---|
| **Recherche** | Par titre, auteur ou catégorie |
| **Emprunt** | Immédiat si le livre est disponible (14 jours) |
| **Réservation** | File d'attente automatique si indisponible |
| **Historique** | Tous les emprunts passés consultables |
| **Profil** | Modification des données personnelles |

---

## 🏗️ Architecture du Projet

```
bib_full_project/
├── public/
│   ├── index.php               # Redirection principale
│   ├── login.php               # Connexion
│   ├── register.php            # Inscription / Activation
│   ├── logout.php              # Déconnexion
│   ├── assets/css/style.css    # Styles globaux
│   ├── admin/
│   │   ├── dashboard.php       # Tableau de bord admin
│   │   ├── students_management.php
│   │   ├── books_management.php
│   │   └── loans_management.php
│   └── students/
│       ├── dashboard.php       # Tableau de bord étudiant
│       ├── books.php           # Catalogue & emprunt
│       ├── profile.php
│       └── history.php
├── includes/
│   ├── db.php                  # Configuration base de données
│   └── auth.php                # Système d'authentification
├── api/
│   ├── admin/
│   │   ├── student_management.php
│   │   ├── book_crud.php
│   │   └── loan_management.php
│   ├── books/
│   │   ├── search.php
│   │   └── get_one.php
│   └── emprunt/
│       ├── request_borrow.php
│       └── request_reserve.php
├── library.sql                 # Schéma complet de la BD
├── .env.example
├── README.md
└── INSTALLATION.md
```

---

## 📊 Base de Données

Le schéma comprend **10 tables** couvrant l'intégralité du domaine métier :

```
┌─────────────┐     ┌─────────────┐     ┌──────────────┐
│    admin    │     │   etudiant  │     │   categorie  │
└─────────────┘     └──────┬──────┘     └──────┬───────┘
                           │                   │
              ┌────────────┼──────────┐         │
              ▼            ▼          ▼         ▼
         ┌─────────┐  ┌────────┐  ┌──────────────┐
         │ emprunt │  │reserver│  │    livre     │
         └────┬────┘  └────────┘  └──────┬───────┘
              │                          │
    ┌─────────┴──────────┐     ┌─────────┴────────┐
    ▼                    ▼     ▼                  ▼
┌──────────────┐   ┌─────────┐ ┌─────────┐ ┌──────────┐
│ prolongation │   │ sanction│ │posseder │ │ message  │
└──────────────┘   └─────────┘ └─────────┘ └──────────┘
```

| Table | Rôle |
|---|---|
| `admin` | Comptes administrateurs |
| `etudiant` | Comptes et données étudiants |
| `livre` | Catalogue des livres |
| `categorie` | Catégories de livres |
| `posseder` | Relation Livre ↔ Catégorie |
| `emprunt` | Historique des emprunts |
| `reserver` | Réservations en file d'attente |
| `prolongation` | Demandes de prolongation |
| `sanction` | Sanctions (optionnel) |
| `message` | Messagerie interne (optionnel) |

---

## 🔄 Flux Principaux

### Flux d'Authentification
```
Admin crée le compte étudiant
        ↓
Étudiant reçoit ses identifiants
        ↓
Activation via register.php
        ↓
Connexion → Dashboard étudiant
```

### Flux d'Emprunt
```
Étudiant recherche un livre
        ↓
   Livre disponible ?
   ┌────┴────┐
  OUI       NON
   │         │
   ▼         ▼
Emprunt   Réservation
14 jours  (file d'attente)
   │
   ▼
Admin enregistre le retour
```

---

## 🛡️ Sécurité

```php
✅  Hachage mots de passe   →  PASSWORD_BCRYPT
✅  Anti-injection SQL       →  Requêtes PDO préparées
✅  Gestion des sessions     →  Sessions PHP sécurisées
✅  Contrôle d'accès         →  RBAC (Admin / Étudiant)
✅  Validation emails        →  FILTER_VALIDATE_EMAIL
✅  Sanitisation des entrées →  htmlspecialchars()
⚙️  Protection CSRF          →  À ajouter selon les besoins
```

---

## 🚀 Installation Rapide

### Prérequis
- PHP 7.4+
- MySQL 5.7+
- Apache 2.4+ avec `mod_rewrite` activé

### Étapes

```bash
# 1. Cloner ou extraire le projet
unzip bib_full_project-complete.zip
cd bib_full_project

# 2. Importer la base de données
mysql -u root -p < library.sql

# 3. Configurer les credentials DB
#    → Modifier includes/db.php avec vos paramètres

# 4. Accéder à l'application
http://localhost/bib_full_project/public/login.php
```

### Compte Admin par défaut
```
Email       : admin@test.com
Mot de passe: admin123
```

> ⚠️ **Important :** Changez ces identifiants dès la première connexion en production.

---

## 🖥️ Utilisation

### Créer un compte étudiant
1. Se connecter en tant qu'**admin**
2. Aller dans **Gestion des Étudiants**
3. Cliquer sur **Ajouter un étudiant** et renseigner son email académique
4. L'étudiant reçoit ses identifiants et s'active via `register.php`

### Enregistrer un prêt
1. L'étudiant recherche un livre depuis son espace
2. Il clique sur **Emprunter** (si disponible) ou **Réserver**
3. L'admin confirme le retour depuis **Gestion des Prêts**

### Approuver une prolongation
1. L'étudiant soumet une demande depuis son historique
2. L'admin la valide ou la refuse depuis le tableau de bord

---

## 🧰 Technologies Utilisées

| Couche | Technologies |
|---|---|
| **Backend** | PHP 7.4+, PDO |
| **Base de données** | MySQL 5.7+ |
| **Frontend** | HTML5, CSS3, Tailwind CSS |
| **JavaScript** | Vanilla JS, Fetch API |
| **Serveur** | Apache 2.4+, .htaccess |

---

## 🐛 Dépannage

| Problème | Solution |
|---|---|
| **404 sur les pages** | Vérifier la structure des dossiers et que `mod_rewrite` est actif |
| **Erreur de connexion BD** | Vérifier les credentials dans `includes/db.php` |
| **Images non affichées** | Créer le dossier `public/assets/images/books/` |
| **Session non conservée** | Redémarrer Apache et vérifier `session.save_path` |
| **Page blanche** | Activer `display_errors` en dev : `ini_set('display_errors', 1)` |

---

## 📦 Checklist Déploiement Production

- [ ] Modifier les credentials de la base de données dans `includes/db.php`
- [ ] Changer l'email et le mot de passe admin par défaut
- [ ] Désactiver le mode debug PHP
- [ ] Activer **HTTPS** (certificat SSL)
- [ ] Configurer les backups automatiques MySQL
- [ ] Vérifier les permissions des fichiers (`chmod 755` pour les dossiers)
- [ ] Tester tous les formulaires et endpoints API
- [ ] Ajouter la protection **CSRF** si exposition publique

---

## 🗺️ Roadmap

Les évolutions envisagées pour les prochaines versions :

- [ ] **Notifications email** automatiques pour les retours en retard
- [ ] **Système d'amendes** (`amende` table + interface admin)
- [ ] **Export PDF/Excel** des statistiques du tableau de bord
- [ ] **API REST documentée** (Swagger/OpenAPI)
- [ ] **Recherche avancée** avec filtres multiples et pagination
- [ ] **Mode mobile-first** amélioré (PWA)
- [ ] **Logs d'audit** — traçabilité de toutes les actions admin
- [ ] **Intégration LDAP** pour l'authentification via annuaire universitaire

---

## 👨‍💻 Pour les Développeurs

### Ajouter une nouvelle fonctionnalité

```
1. Créer la table BD si nécessaire   →  library.sql
2. Créer l'API endpoint              →  api/<module>/action.php
3. Créer la page UI correspondante   →  public/<role>/page.php
4. Ajouter le lien dans le dashboard →  public/<role>/dashboard.php
```

**Exemple — Ajouter la gestion des amendes :**
```
1. Ajouter table `amende` dans library.sql
2. Créer api/admin/penalty_management.php
3. Créer public/admin/penalties.php
4. Ajouter le lien dans public/admin/dashboard.php
```

### Points d'apprentissage couverts
- Architecture MVC simple avec PHP natif
- API REST sans framework
- Authentification sécurisée (BCRYPT + Sessions)
- CRUD avec PDO et requêtes préparées
- Fetch API JavaScript pour les appels asynchrones
- Tailwind CSS pour le styling rapide

---

## 📄 Licence

Projet open source — Libre d'utilisation, de modification et de distribution.

---

<div align="center">
  <sub>Construit avec ❤️ pour la gestion intelligente des bibliothèques universitaires.</sub>
</div>
