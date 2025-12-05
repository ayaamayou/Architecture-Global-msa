# Application Microservices Bancaire

Ce projet est une implémentation de **l'Architecture des Microservices (MSA)** pour une plateforme bancaire simplifiée. Il a été développé dans le cadre d'un **TP** (Travail Pratique) afin d'apprendre les concepts de **Spring Boot** et **Spring Cloud**.

## Vue d'ensemble

L'application est composée des services suivants :

1. **Config Server**  
   Gestion de la configuration centralisée pour tous les microservices. Il stocke les fichiers **`application.properties`** (ou **`.yml`**) dans un répertoire Git et les sert aux clients dynamiquement.

2. **Eureka Discovery Server**  
   Serveur de registre permettant aux microservices de découvrir et de communiquer entre eux de manière dynamique.

3. **Gateway Service**  
   Point d'entrée pour les requêtes des clients. Il gère le routage des requêtes vers les services en arrière-plan et applique des filtres, l'authentification et la gestion des logs.

4. **Account Service**  
   Gère les comptes bancaires, incluant les opérations CRUD. Ce service communique avec le service **Customer** lorsque nécessaire.

5. **Customer Service**  
   Gère les données des clients et expose des points de terminaison pour la gestion des comptes ou d'autres services.

## Architecture du projet

Client
|
Gateway Service (Spring Cloud Gateway)
|
├─ Account Service
|
└─ Customer Service
|
└─ Config Server (configuration centrale)

## Fonctionnalités principales

- **Service Discovery** avec **Eureka**
- **Configuration centralisée** avec **Spring Cloud Config**
- **API Gateway** pour le routage et le filtrage des requêtes
- **REST APIs** pour la gestion des comptes et des clients
- **Communication entre microservices** via **REST** et **Feign clients**
- **Résilience** avec **Circuit Breaker** (Resilience4J)

## Tech Stack

- **Java 17**
- **Spring Boot 4.0**
- **Spring Cloud 2025.1.0**
- **Spring Cloud Gateway**
- **Eureka Discovery Server**
- **Spring Cloud Config**
- **H2 Database** (base de données en mémoire pour les tests)
- **Lombok**
- **Maven**

## Comment exécuter l'application

1. Démarre le **Config Server**.
2. Démarre le **Eureka Server**.
3. Démarre le **Gateway Service**.
4. Démarre les services **Customer** et **Account**.
5. Accède aux points de terminaison via le **gateway** :  
   `http://localhost:9999/...`

## Notes

- Assure-toi d'utiliser des versions compatibles de **Spring Boot** et **Spring Cloud** pour éviter les conflits de dépendances.
- Le **gateway** achemine dynamiquement les requêtes vers les services enregistrés dans **Eureka**.
- Le **Config Server** fournit la configuration centrale pour tous les services.
- Ce projet est un exercice d'apprentissage sur les microservices et l'orchestration des services.

---

### **Description sur GitHub**

Voici un exemple de description que tu peux ajouter dans ton dépôt GitHub :

**Description GitHub** :
> **Application Microservices Bancaire** est une implémentation de l'architecture de microservices pour une plateforme bancaire simplifiée. Le projet couvre des concepts avancés de Spring Boot et Spring Cloud, y compris la découverte de services avec Eureka, la configuration centralisée avec Spring Cloud Config, et la gestion des requêtes via un API Gateway avec Spring Cloud Gateway.

---

### **Mise à jour du dépôt GitHub**

1. **Ajout du fichier README.md** : Assure-toi que ton fichier **README.md** contient toutes les informations pertinentes.
2. **Commit et push du fichier** :
    - Ouvre ton terminal et navigue vers ton répertoire de projet.
    - Exécute les commandes suivantes pour ajouter, committer et pousser les modifications sur GitHub :

```bash
git add README.md
git commit -m "Ajout du README avec la description du projet"
git push origin master
