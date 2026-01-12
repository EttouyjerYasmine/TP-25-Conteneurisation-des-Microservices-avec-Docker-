# TP-25-Conteneurisation-des-Microservices-avec-Docker-

# Lab : Microservices avec Docker et Spring Boot

## 📋 Présentation

Ce laboratoire pratique vous guide dans la création et le déploiement d'une architecture microservices en utilisant Docker, Spring Boot et Consul pour la découverte de services.

## 🎯 Objectifs d'Apprentissage

À la fin de ce lab, vous serez capable de :

- **Expliquer** l'utilité de Docker dans une architecture microservices
- **Créer** des Dockerfiles multi-stage pour Spring Boot
- **Orchestrer** plusieurs conteneurs avec Docker Compose
- **Comprendre** la communication réseau entre conteneurs
- **Vérifier** l'enregistrement automatique dans Consul
- **Diagnostiquer** les problèmes courants

## 🏗️ Architecture

L'application se compose de :

1. **MySQL** - Base de données
2. **Consul** - Service discovery et configuration
3. **phpMyAdmin** - Interface de gestion MySQL
4. **Gateway Service** - Point d'entrée API (port 8888)
5. **Client Service** - Gestion des clients (port 8088)
6. **Voiture Service** - Gestion des voitures (port 8089)

## 🚀 Démarrage Rapide

### Installation
```bash
# 1. Copier tous les fichiers dans un dossier
# 2. Démarrer tous les services
docker-compose up -d

# 3. Vérifier que tout fonctionne
docker-compose ps
```

## ✅ Vérifications

### 1. Consul UI (Service Discovery)
- **URL** : http://localhost:8500
- **Attendu** : Voir les 3 services Spring Boot enregistrés

### 2. phpMyAdmin (Base de données)
- **URL** : http://localhost:8081
- **Connexion** : mysql / root / root
- **Attendu** : Voir les bases de données des services

### 3. Services Spring Boot
- **Gateway** : http://localhost:8888/actuator/health
- **Client** : http://localhost:8088/actuator/health  
- **Voiture** : http://localhost:8089/actuator/health

## 🔧 Points Clés à Comprendre

### Réseau Docker
- **Dans un conteneur** : Utiliser les noms de services (`mysql`, `consul`)
- **Sur votre machine** : Utiliser `localhost`
- **Communication** : Tous les services communiquent via le réseau Docker interne

### Docker Multi-stage
- **Étape 1** : Build avec Maven (gros environnement)
- **Étape 2** : Runtime avec JRE seulement (image légère)

### Service Discovery
- Consul enregistre automatiquement les services
- Les services se découvrent via Consul
- Health checks automatiques

## 🐛 Dépannage Courant

### Si les services n'apparaissent pas dans Consul
```bash
docker-compose logs [nom-service]
docker-compose restart [nom-service]
```

### Si un service ne démarre pas
```bash
# Vérifier les dépendances
docker-compose ps
# Vérifier les logs
docker logs [conteneur]
```

### Si les ports sont déjà utilisés
```bash
# Changer les ports dans docker-compose.yml
# Ou libérer les ports
sudo lsof -i :8888
```

## 📚 Concepts Importants

1. **Isolation** : Chaque service dans son propre conteneur
2. **Portabilité** : Même environnement partout
3. **Orchestration** : Gestion simplifiée avec Docker Compose
4. **Discovery** : Services qui se trouvent automatiquement
5. **Health Checks** : Surveillance automatique de l'état

## 🧪 Pour Aller Plus Loin

- Ajouter un service supplémentaire
- Configurer le load balancing
- Ajouter des volumes pour la persistance
- Implémenter des circuits breakers
- Configurer la mise à l'échelle automatique

## 📞 Support

Réalisé par : Ettouyjer yasmine.

Encadré par : Pr.Mohamed Lechgar.

---

**Durée estimée** : 2-3 heures  
**Niveau** : Intermédiaire  
**Prérequis** : Connaissances de base en Docker et Spring Boot
