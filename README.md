# TP 24 : Conteneurisation Spring Angular

Ce projet présente la conteneurisation complète d'une application **Smart Home** composée d'un backend Spring Boot et d'un frontend Angular, orchestrés avec une base de données MySQL.

## 🚀 Architecture Containerisée

L'application est composée de 4 services Docker :

1.  **Backend** (`smart-home-backend`):
    -   Basé sur Spring Boot 3.5.8.
    -   Port exposé : `8085`.
    -   Construit via un Dockerfile multi-stage (Maven + JDK 17 Alpine).

2.  **Frontend** (`smart-home-frontend`):
    -   Basé sur Angular.
    -   Port exposé : `80`.
    -   Servi par Nginx (Reverse Proxy vers l'API backend).
    -   Construit via un Dockerfile multi-stage (Node + Nginx).

3.  **Base de Données** (`mysql`):
    -   MySQL 8.0.
    -   Port : `3306`.
    -   Persistance via volume Docker `mysql_data`.

4.  **Admin DB** (`phpmyadmin`):
    -   Interface de gestion MySQL.
    -   Port exposé : `8081`.

## 📸 Aperçu de l'Application

L'interface frontend une fois lancée :

![Smart Home Frontend](capture/1.png)

## 🛠️ Instructions de Lancement

Assurez-vous d'avoir Docker et Docker Compose installés.

### 1. Construire et Démarrer les Conteneurs

À la racine du projet, exécutez :

```bash
docker-compose up --build
```

### 2. Accéder aux Services

-   **Frontend (Application)**: [http://localhost](http://localhost)
-   **Backend API**: [http://localhost:8085](http://localhost:8085)
-   **PhpMyAdmin**: [http://localhost:8081](http://localhost:8081) (User: `root`, Pass: `root`)

### 3. Vérifier l'État

```bash
docker-compose ps
```

## 📝 Configuration Techniques

-   **Réseau**: Les services communiquent via le bridge network `smart-house-network`.
-   **Dépendances**: Le backend attend que MySQL soit "healthy" avant de démarrer.
-   **Reverse Proxy**: Nginx est configuré (`nginx.conf`) pour rediriger les appels `/api` vers le backend.
