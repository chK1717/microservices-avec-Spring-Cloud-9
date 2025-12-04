# Microservices avec Spring Cloud

## Architecture du Projet

Ce projet implémente une architecture microservices utilisant Spring Cloud avec les composants suivants :

### Services

- **Eureka Server** (Port 8761) - Serveur de découverte et registre des services
- **Gateway** (Port 8888) - Passerelle API pour router les requêtes
- **Service Client** (Port 8088) - Gestion des clients
- **Service Voiture** (Port 8089) - Gestion des voitures

### Tableau de bord Eureka

![Eureka Dashboard](eureka-dashboard.png)

Le tableau de bord Eureka montre tous les services enregistrés :
- **GATEWAY** - Passerelle API
- **SERVICE-CLIENT** - Service de gestion des clients
- **SERVICE-VOITURE** - Service de gestion des voitures

## Démarrage du Projet

1. Démarrer Eureka Server :
```bash
cd eureka-server
mvn spring-boot:run
```

2. Démarrer les microservices :
```bash
cd client
mvn spring-boot:run

cd voiture
mvn spring-boot:run

cd gateway
mvn spring-boot:run
```

## Endpoints Disponibles

### Via Gateway (http://localhost:8888)

**Service Client :**
- `GET /clients` - Récupérer tous les clients
- `GET /client/{id}` - Récupérer un client par ID

**Service Voiture :**
- `GET /voitures` - Récupérer toutes les voitures
- `GET /voitures/{id}` - Récupérer une voiture par ID
- `GET /voitures/client/{id}` - Récupérer les voitures d'un client
- `POST /voitures/{clientId}` - Créer une nouvelle voiture
- `PUT /voitures/{id}` - Mettre à jour une voiture

## Accès Eureka Dashboard

Visitez http://localhost:8761 pour voir le tableau de bord Eureka et l'état de tous les services enregistrés.
