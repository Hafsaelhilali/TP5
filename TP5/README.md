# TP-5 : 

## Description

Ce projet illustre l’intégration de Spring Boot avec Hibernate pour gérer la persistance 
des données via des entités JPA et réaliser des opérations CRUD à l’aide de Spring Data 
JPA. Il utilise une base de données externe (MySQL/PostgreSQL) pour stocker les données
et gère les transactions automatiquement via Spring. Le projet montre les bonnes pratiques 
pour configurer Spring Boot, créer des entités, des repositories et des services pour 
manipuler les données.

## Technologies

Java 17+

Spring Boot

Hibernate / JPA

Spring Data JPA

Maven

MySQL / PostgreSQL

## Configuration

Les propriétés de la base de données sont définies dans src/main/resources/application.properties :

spring.datasource.url=jdbc:mysql://localhost:3306/nom_de_la_bdd
spring.datasource.username=root
spring.datasource.password=votre_mot_de_passe
spring.jpa.database-platform=org.hibernate.dialect.MySQLDialect
spring.jpa.hibernate.ddl-auto=update

## Structure du projet
src/
├─ main/
│   ├─ java/com/example/demo/
│   │   ├─ DemoApplication.java
│   │   ├─ entity/        # Entités JPA
│   │   ├─ repository/    # Repositories Spring Data
│   │   └─ service/       # Services métier
│   └─ resources/
│       └─ application.properties





## Exécution

# Build du projet :

mvn clean package


# Lancer l’application :

mvn spring-boot:run

Auteur : Imad Ait Belmouden

<img width="1803" height="958" alt="Screenshot 2025-10-25 182851" src="https://github.com/user-attachments/assets/3c04faef-ee15-4c8d-96ae-784d78f0dff2" />
<img width="849" height="589" alt="index" src="https://github.com/user-attachments/assets/38fbebe9-07e4-42ba-bb0a-235c4e75b1ff" />

