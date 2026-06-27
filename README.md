## 💼 JobConnect - Plateforme de recherche d’emploi

**JobConnect** est une application web de mise en relation entre recruteurs et candidats, inspirée de plateformes comme *Indeed*. Elle permet aux utilisateurs de publier, consulter et postuler à des offres d’emploi de manière simple et rapide.

Le projet est développé avec **React**, **PHP**, **MySQL (via MySQL Workbench)** et stylisé avec **Tailwind CSS**.



## 🚀 Technologies utilisées

* ⚛️ **Frontend : React.js**
* 🧠 **Backend : PHP (API / logique serveur)**
* 🗄️ **Base de données : MySQL (gérée avec MySQL Workbench)**
* 🎨 **UI Design : Tailwind CSS**
* 🔗 **Communication : API REST / requêtes HTTP**



## 🏗️ Architecture du projet

JobConnect suit une architecture **client / serveur** simple et efficace :

* **Frontend (React)** : gère l’interface utilisateur et l’expérience utilisateur
* **Backend (PHP)** : gère la logique métier, l’authentification et les opérations sur la base de données
* **Base de données (MySQL)** : stocke les utilisateurs, offres d’emploi et candidatures



### 🔗 Schéma de fonctionnement

```text id="jobc1"
React Frontend
      ↓ (HTTP requests)
PHP Backend (API)
      ↓
MySQL Database


## 📌 Fonctionnalités principales

### 👤 Candidats

* Création de profil
* Consultation des offres d’emploi
* Recherche et filtrage des offres
* Candidature en ligne

### 🧑‍💼 Recruteurs

* Publication d’offres d’emploi
* Gestion des annonces
* Consultation des candidatures reçues

### 📊 Système global

* Authentification utilisateur
* Gestion des rôles (candidat / recruteur)
* Tableau de bord personnalisé

---

## 🎨 Interface utilisateur

L’interface est conçue avec **Tailwind CSS** afin de garantir :

* Design moderne et responsive
* Expérience utilisateur fluide
* Compatibilité mobile et desktop

---

## 🗄️ Base de données (MySQL Workbench)

La base de données est modélisée et gérée via **MySQL Workbench**.

Principales tables :

* `users` (candidats et recruteurs)
* `jobs` (offres d’emploi)
* `applications` (candidatures)
* `profiles` (informations utilisateur)

---

## ⚙️ Résumé

JobConnect est une application full-stack qui :

* Utilise **React** pour une interface dynamique
* Utilise **PHP** pour la logique backend
* Utilise **MySQL** pour stocker les données
* Utilise **Tailwind CSS** pour un design moderne

NB: les diagrammes se trouvent dans Diagrammes et le PPTx dans le directoire root Presentation_du_projet.pptx
* ajouter un **diagramme UML**
* ou améliorer ça pour une **présentation de soutenance (PowerPoint)**
