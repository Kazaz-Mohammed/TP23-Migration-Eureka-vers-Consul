# TP 23 : Migration de Eureka vers Consul

Ce projet démontre la migration d'un système de microservices de Eureka vers Consul pour la découverte de services.

## 📸 Résultat de la Migration

Après la migration, tous les services sont enregistrés et opérationnels dans Consul :

![Interface Consul - Vue d'ensemble](images/cap1.png)

## 🎯 Objectifs

- ✅ Comprendre la logique d'une migration de service discovery (Eureka → Consul)
- ✅ Configurer Consul pour enregistrer et découvrir des microservices
- ✅ Conteneuriser et déployer l'ensemble avec Docker et Docker Compose

## 📋 Architecture

Le projet contient les services suivants :
- **SERVICE-CLIENT** (port 8088) - Service de gestion des clients
- **SERVICE-CAR** (port 8082) - Service de gestion des voitures
- **SERVICE-GATEWAY** (port 8888) - Gateway API pour router les requêtes
- **Consul** (port 8500) - Service discovery et configuration

## 🚀 Démarrage Rapide

### Option 1 : Avec Docker Compose (Recommandé)

1. **Lancer tous les services** :
   ```bash
   docker-compose up -d
   ```

2. **Vérifier les logs** :
   ```bash
   docker-compose logs -f
   ```

3. **Accéder à l'interface Consul** :
   Ouvrir http://localhost:8500 dans votre navigateur

   ![Interface Consul](images/cap1.png)

4. **Arrêter les services** :
   ```bash
   docker-compose down
   ```

### Option 2 : Mode Développement Local

#### Prérequis
- Java 17+
- Maven 3.6+
- MySQL installé et configuré
- Consul installé localement

#### Installation de Consul

1. **Télécharger Consul** :
   - Windows : https://releases.hashicorp.com/consul/
   - Extraire dans un dossier (ex: `C:\Consul`)
   - Ajouter au PATH

2. **Démarrer Consul en mode dev** :
   ```bash
   consul agent -dev
   ```
   Ou sur Windows :
   ```bash
   consul.exe agent -dev
   ```

3. **Vérifier Consul** :
   Ouvrir http://localhost:8500

#### Lancer les Services

1. **Démarrer MySQL** :
   - Créer les bases de données :
     - `Micro_ClientDB` sur le port 3309
     - `carservicedb` sur le port 3306

2. **Démarrer les services** (dans des terminaux séparés) :

   **Service Client** :
   ```bash
   cd client
   mvn spring-boot:run
   ```

   **Service Car** :
   ```bash
   cd car
   mvn spring-boot:run
   ```

   **Service Gateway** :
   ```bash
   cd gateway
   mvn spring-boot:run
   ```

## 🔍 Vérification de la Migration

### Dans l'Interface Web de Consul

1. Ouvrir http://localhost:8500
2. Aller dans la section **Services**
3. Vérifier que les services suivants sont listés :
   - `SERVICE-CLIENT`
   - `SERVICE-CAR`
   - `SERVICE-GATEWAY`

![Liste des Services dans Consul](images/cap2.png)

### Vérifier l'État des Services

Cliquer sur chaque service pour voir :
- Nombre d'instances
- État de santé (passing/warning/critical)
- Adresse/port
- Tags et métadonnées

![Détails du Service SERVICE-CLIENT](images/cap3.png)

![Détails du Service SERVICE-CAR](images/cap4.png)

![Détails du Service SERVICE-GATEWAY](images/cap5.png)

## 📝 Changements Effectués lors de la Migration

### 1. Dépendances Maven (`pom.xml`)

**Avant (Eureka)** :
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

**Après (Consul)** :
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-consul-discovery</artifactId>
</dependency>
```

### 2. Configuration (`application.yml`)

**Ajout de la configuration Consul** :
```yaml
spring:
  cloud:
    consul:
      host: localhost
      port: 8500
      discovery:
        service-name: SERVICE-CLIENT
```

**Suppression de la configuration Eureka** :
```yaml
# Supprimé :
# eureka:
#   client:
#     service-url:
#       defaultZone: http://localhost:8761/eureka/
```

### 3. Classes Principales

Ajout de l'annotation `@EnableDiscoveryClient` (optionnelle avec Spring Cloud, mais recommandée pour clarté) :
```java
@SpringBootApplication
@EnableDiscoveryClient
public class ClientApplication {
    // ...
}
```

## 🐳 Configuration Docker

### Structure Docker

- **Consul** : Image officielle `consul:latest`
- **MySQL** : Deux instances (client et car)
- **Services** : Build multi-stage avec Maven et JRE

### Variables d'Environnement

Les services supportent les variables d'environnement suivantes :
- `SPRING_CLOUD_CONSUL_HOST` : Hôte Consul (défaut: localhost)
- `SPRING_DATASOURCE_URL` : URL de la base de données
- `SPRING_DATASOURCE_USERNAME` : Nom d'utilisateur DB
- `SPRING_DATASOURCE_PASSWORD` : Mot de passe DB

## 🔧 Commandes Utiles

### Docker Compose

```bash
# Démarrer tous les services
docker-compose up -d

# Voir les logs
docker-compose logs -f [service-name]

# Redémarrer un service
docker-compose restart [service-name]

# Arrêter tous les services
docker-compose down

# Rebuild les images
docker-compose build
```

### Consul

```bash
# Démarrer Consul en mode dev
consul agent -dev

# Lister les services
consul catalog services

# Informations sur un service
consul catalog service SERVICE-CLIENT

# Consul UI
# Ouvrir http://localhost:8500
```

## 📊 Ports Utilisés

| Service | Port | Description |
|---------|------|-------------|
| Consul | 8500 | Interface Web et API |
| SERVICE-CLIENT | 8088 | Service Client |
| SERVICE-CAR | 8083 | Service Car (externe) / 8082 (interne) |
| SERVICE-GATEWAY | 8889 | API Gateway (externe) / 8888 (interne) |
| MySQL Client | 3309 | Base de données Client |
| MySQL Car | 3307 | Base de données Car (externe) / 3306 (interne) |

> **Note** : Les ports externes peuvent différer des ports internes dans Docker pour éviter les conflits avec les services locaux.

## ✅ Vérifications Post-Migration

1. ✅ Tous les services démarrent sans erreur
2. ✅ Les services s'enregistrent dans Consul
3. ✅ Les services sont visibles dans l'interface Consul UI
4. ✅ L'état de santé est "passing" pour tous les services
5. ✅ Le Gateway peut découvrir et router vers les autres services

## 🔄 Différences entre Eureka et Consul

| Fonctionnalité | Eureka | Consul |
|----------------|--------|--------|
| Découverte de services | ✅ | ✅ |
| Health checks | ✅ | ✅ |
| Configuration centralisée | ❌ | ✅ (KV Store) |
| Multi-datacenter | Limité | ✅ Native |
| Interface Web | ✅ | ✅ |
| Développeur | Netflix | HashiCorp |

## 🐛 Résolution de Problèmes

### Les services ne s'enregistrent pas dans Consul

1. Vérifier que Consul est démarré : `consul members`
2. Vérifier la configuration dans `application.yml`
3. Vérifier les logs des services pour les erreurs de connexion

### Erreur de connexion à la base de données

1. Vérifier que MySQL est démarré
2. Vérifier les ports et les credentials
3. Vérifier que les bases de données existent ou sont créables

### Gateway ne route pas vers les services

1. Vérifier que tous les services sont enregistrés dans Consul
2. Vérifier la configuration du Gateway (discovery.locator.enabled)
3. Vérifier les logs du Gateway

## 📚 Ressources

- [Documentation Consul](https://www.consul.io/docs)
- [Spring Cloud Consul](https://spring.io/projects/spring-cloud-consul)
- [Docker Compose Documentation](https://docs.docker.com/compose/)

## 👥 Auteur

Migration effectuée dans le cadre du TP 23 - Migration Eureka vers Consul

