# Projet Java avec Analyse de Qualité

Projet Java refactorisé et personnalisé avec intégration SonarQube pour l'analyse de qualité du code.

## Description

Ce projet est une application Java simple avec des scripts de déploiement automatisé et une configuration SonarQube pour l'analyse statique du code. Le projet a été refactorisé et personnalisé pour améliorer la qualité et la maintenabilité du code.

## Stack Technique

- Java 17
- Maven
- JUnit 4
- SonarQube (analyse de qualité)
- Docker (pour SonarQube)

## Structure du Projet

```
.
├── simple-java-project/    # Application Java principale
│   ├── src/                # Code source
│   └── pom.xml            # Configuration Maven
├── scripts/                # Scripts de déploiement
│   ├── start-sonarqube.sh  # Script Linux/Mac
│   └── start-sonarqube.ps1 # Script Windows
└── docs/                   # Documentation
```

## Installation

### Prérequis

- Java 17 ou supérieur
- Maven 3.6 ou supérieur
- Docker (pour SonarQube)

### Étapes d'installation

1. Cloner ou télécharger le projet
2. Installer les dépendances Maven :
```bash
cd simple-java-project
mvn clean install
```

## Utilisation

### Compilation du projet

```bash
cd simple-java-project
mvn clean package
```

### Exécution des tests

```bash
cd simple-java-project
mvn test
```

### Lancement de SonarQube

**Sur Linux/Mac :**
```bash
./scripts/start-sonarqube.sh
```

**Sur Windows :**
```powershell
.\scripts\start-sonarqube.ps1
```

SonarQube sera accessible sur `http://localhost:9000` avec les identifiants par défaut :
- Login: `admin`
- Password: `admin`

### Analyse SonarQube

Après avoir lancé SonarQube, exécutez l'analyse :
```bash
cd simple-java-project
mvn sonar:sonar
```

## Auteur

**Fadoua Ougas**
