# Architecture Hexagonale - Weather Alert Service

## 📐 Vue d'ensemble

Ce projet suit une **architecture hexagonale (ports & adapters)** pour séparer clairement la logique métier des détails techniques.

### Principes
- ✅ **Indépendance du domaine** : Le cœur métier ne dépend d'aucun framework
- ✅ **Inversion de dépendance** : L'infrastructure dépend du domaine
- ✅ **Testabilité** : Chaque couche est testable indépendamment
- ✅ **Flexibilité** : Changement facile des technologies sans toucher au métier

---

## 🏗️ Structure du projet

```
weather-alert-service/
│
├── src/main/java/com/meteo/weatheralert/
│   │
│   ├── domain/                                    # ⬡ HEXAGONE (Domaine métier)
│   │   │
│   │   ├── model/                                 # Entités et Value Objects
│   │   │   ├── WeatherAlert.java                 # Entité principale
│   │   │   ├── WeatherData.java                  # Value Object
│   │   │   ├── Location.java                     # Value Object
│   │   │   ├── AlertSeverity.java                # Enum (INFO, WARNING, DANGER, CRITICAL)
│   │   │   └── AlertType.java                    # Enum (TEMPERATURE, WIND, STORM, etc.)
│   │   │
│   │   ├── port/                                  # Interfaces (contrats)
│   │   │   │
│   │   │   ├── in/                               # Ports d'entrée (Use Cases)
│   │   │   │   ├── CreateWeatherAlertUseCase.java
│   │   │   │   ├── GetActiveAlertsUseCase.java
│   │   │   │   ├── SubscribeToAlertsUseCase.java
│   │   │   │   └── CheckWeatherConditionsUseCase.java
│   │   │   │
│   │   │   └── out/                              # Ports de sortie (SPI)
│   │   │       ├── WeatherDataProvider.java      # Récupérer données météo
│   │   │       ├── AlertRepository.java          # Persister alertes
│   │   │       ├── AlertNotifier.java            # Notifier via SSE
│   │   │       └── AlertEventPublisher.java      # Publier événements
│   │   │
│   │   ├── service/                               # Services du domaine
│   │   │   ├── WeatherAlertDomainService.java    # Logique métier
│   │   │   └── AlertEvaluator.java               # Évaluation des conditions
│   │   │
│   │   └── exception/                             # Exceptions métier
│   │       ├── WeatherDataUnavailableException.java
│   │       ├── InvalidLocationException.java
│   │       └── AlertThresholdExceededException.java
│   │
│   ├── application/                               # ⚙️ COUCHE APPLICATION
│   │   │
│   │   ├── usecase/                               # Implémentation des use cases
│   │   │   ├── CreateWeatherAlertUseCaseImpl.java
│   │   │   ├── GetActiveAlertsUseCaseImpl.java
│   │   │   ├── SubscribeToAlertsUseCaseImpl.java
│   │   │   └── CheckWeatherConditionsUseCaseImpl.java
│   │   │
│   │   └── service/                               # Services applicatifs
│   │       └── AlertOrchestrator.java            # Orchestration des use cases
│   │
│   └── infrastructure/                            # 🔌 ADAPTERS (Infrastructure)
│       │
│       ├── adapter/
│       │   │
│       │   ├── in/                                # Adapters d'entrée
│       │   │   │
│       │   │   ├── rest/                         # API REST
│       │   │   │   ├── WeatherAlertResource.java # Endpoints CRUD
│       │   │   │   ├── AlertStreamResource.java  # SSE endpoint
│       │   │   │   ├── dto/                      # DTOs pour API REST
│       │   │   │   │   ├── WeatherAlertRequest.java
│       │   │   │   │   ├── WeatherAlertResponse.java
│       │   │   │   │   └── LocationRequest.java
│       │   │   │   └── mapper/                   # Mappers manuels
│       │   │   │       └── WeatherAlertMapper.java
│       │   │   │
│       │   │   └── scheduler/                    # Tâches planifiées
│       │   │       └── WeatherCheckScheduler.java # Vérification périodique
│       │   │
│       │   └── out/                               # Adapters de sortie
│       │       │
│       │       ├── client/                       # Clients API externes
│       │       │   ├── OpenWeatherMapClient.java # REST Client vers OpenWeatherMap
│       │       │   ├── OpenWeatherMapAdapter.java # Implémente WeatherDataProvider
│       │       │   ├── dto/                      # DTOs de l'API externe
│       │       │   │   ├── OpenWeatherResponse.java
│       │       │   │   ├── WeatherMain.java
│       │       │   │   ├── Wind.java
│       │       │   │   └── Clouds.java
│       │       │   └── mapper/
│       │       │       └── WeatherDataMapper.java # DTO externe → Domain
│       │       │
│       │       ├── persistence/                  # Persistence (en mémoire)
│       │       │   ├── InMemoryAlertRepository.java # Implémente AlertRepository
│       │       │   └── entity/
│       │       │       └── AlertEntity.java      # Si différent du domain
│       │       │
│       │       └── notification/                 # Notification via SSE
│       │           ├── SSEAlertNotifier.java     # Implémente AlertNotifier
│       │           └── BroadcastService.java     # Gestion connexions SSE
│       │
│       ├── config/                                # Configuration
│       │   ├── ApplicationConfig.java            # Config générale
│       │   ├── ClientConfig.java                 # Config REST clients
│       │   └── SchedulerConfig.java              # Config schedulers
│       │
│       └── exception/                             # Gestion des erreurs
│           ├── GlobalExceptionHandler.java       # Exception mappers
│           └── ErrorResponse.java                # DTO d'erreur
│
├── src/main/resources/
│   ├── application.properties                     # Configuration Quarkus
│   ├── application-dev.properties                 # Config développement
│   └── application-prod.properties                # Config production
│
└── src/test/java/com/meteo/weatheralert/
    ├── domain/
    │   ├── model/
    │   │   └── WeatherAlertTest.java
    │   └── service/
    │       └── WeatherAlertDomainServiceTest.java
    │
    ├── application/
    │   └── usecase/
    │       └── CreateWeatherAlertUseCaseImplTest.java
    │
    └── infrastructure/
        └── adapter/
            ├── in/
            │   └── rest/
            │       └── WeatherAlertResourceTest.java
            └── out/
                └── client/
                    └── OpenWeatherMapClientTest.java
```

---

## 📦 Responsabilités des couches

### 🔷 Domain (Hexagone - Cœur métier)

**Caractéristiques :**
- ✅ **0 dépendance externe** (Java pur uniquement)
- ✅ Contient toute la logique métier
- ✅ Définit les contrats (ports) que l'infrastructure doit respecter

**Composants :**
- **model/** : Entités métier (WeatherAlert, WeatherData, Location)
- **port/in/** : Interfaces des use cases (ce que l'application propose)
- **port/out/** : Interfaces SPI (ce dont le domaine a besoin)
- **service/** : Logique métier pure (règles de gestion)
- **exception/** : Exceptions métier

**Exemples :**
```java
// port/in/CreateWeatherAlertUseCase.java
public interface CreateWeatherAlertUseCase {
    WeatherAlert createAlert(Location location);
}

// port/out/WeatherDataProvider.java
public interface WeatherDataProvider {
    WeatherData getWeatherData(Location location);
}
```

---

### ⚙️ Application (Couche applicative)

**Caractéristiques :**
- ✅ Implémente les use cases (ports/in)
- ✅ Orchestre les appels au domaine et aux ports/out
- ✅ Gère les transactions et la coordination

**Composants :**
- **usecase/** : Implémentations des use cases
- **service/** : Services d'orchestration

**Exemples :**
```java
// usecase/CreateWeatherAlertUseCaseImpl.java
@ApplicationScoped
public class CreateWeatherAlertUseCaseImpl implements CreateWeatherAlertUseCase {
    
    @Inject
    WeatherDataProvider weatherDataProvider; // port/out
    
    @Inject
    AlertRepository alertRepository; // port/out
    
    @Override
    public WeatherAlert createAlert(Location location) {
        WeatherData data = weatherDataProvider.getWeatherData(location);
        // Logique d'orchestration...
        return alertRepository.save(alert);
    }
}
```

---

### 🔌 Infrastructure (Adapters)

**Caractéristiques :**
- ✅ Implémente les ports/out (adapters de sortie)
- ✅ Expose l'application via REST, SSE, Scheduler (adapters d'entrée)
- ✅ Contient toutes les dépendances techniques (Quarkus, Jackson, etc.)

**Composants :**

#### Adapters d'entrée (in/)
- **rest/** : Controllers REST (expose l'API)
- **scheduler/** : Tâches planifiées

#### Adapters de sortie (out/)
- **client/** : Clients REST externes (OpenWeatherMap)
- **persistence/** : Repositories concrets
- **notification/** : Broadcasting SSE

**Exemples :**
```java
// adapter/in/rest/WeatherAlertResource.java
@Path("/api/alerts")
public class WeatherAlertResource {
    
    @Inject
    CreateWeatherAlertUseCase createAlertUseCase; // port/in
    
    @POST
    public Response createAlert(LocationRequest request) {
        // Mapping DTO → Domain
        // Appel use case
        // Mapping Domain → DTO
    }
}

// adapter/out/client/OpenWeatherMapAdapter.java
@ApplicationScoped
public class OpenWeatherMapAdapter implements WeatherDataProvider {
    
    @RestClient
    OpenWeatherMapClient client;
    
    @Override
    public WeatherData getWeatherData(Location location) {
        // Appel API externe
        // Mapping DTO externe → Domain
    }
}
```

---

## 🔄 Flux de dépendances

```
Infrastructure → Application → Domain
        ↓            ↓
    (implémente) (utilise)
```

**Règles strictes :**
- ✅ Infrastructure **dépend de** Application et Domain
- ✅ Application **dépend de** Domain uniquement
- ❌ Domain **ne dépend de RIEN** (isolation totale)

**Ce qui signifie :**
- ❌ Pas d'import `jakarta.*`, `io.quarkus.*`, `com.fasterxml.*` dans le domain
- ❌ Pas d'annotations `@Path`, `@Inject`, `@Entity` dans le domain
- ✅ Domain = Java pur (interfaces + POJOs)

---

## 🎯 Avantages de cette architecture

### 1. Testabilité
- Tests unitaires du domaine **sans infrastructure**
- Mock facile des ports/out
- Tests d'intégration isolés

### 2. Flexibilité
- Changement d'API météo (OpenWeather → MeteoFrance) → 1 seul adapter à modifier
- Changement de persistence (Mémoire → PostgreSQL) → 1 seul adapter à modifier
- Changement de framework (Quarkus → Spring) → Domain inchangé

### 3. Maintenabilité
- Séparation claire des responsabilités
- Logique métier centralisée et protégée
- Évolution indépendante des couches

### 4. Clean Code
- Respect des principes SOLID
- Dependency Inversion Principle (DIP)
- Single Responsibility Principle (SRP)

---

## 🚀 Workflow de développement

### 1. Commencer par le Domain
```java
// 1. Créer les entités
domain/model/WeatherAlert.java

// 2. Définir les use cases (ports/in)
domain/port/in/CreateWeatherAlertUseCase.java

// 3. Définir les besoins externes (ports/out)
domain/port/out/WeatherDataProvider.java

// 4. Implémenter la logique métier
domain/service/WeatherAlertDomainService.java
```

### 2. Implémenter l'Application
```java
// Implémenter les use cases
application/usecase/CreateWeatherAlertUseCaseImpl.java
```

### 3. Créer les Adapters
```java
// Adapter REST (entrée)
infrastructure/adapter/in/rest/WeatherAlertResource.java

// Adapter API météo (sortie)
infrastructure/adapter/out/client/OpenWeatherMapAdapter.java
```

---

## 📚 Ressources

- [Architecture Hexagonale - Alistair Cockburn](https://alistair.cockburn.us/hexagonal-architecture/)
- [Clean Architecture - Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Quarkus Documentation](https://quarkus.io/guides/)

---

## ✅ Checklist de conformité

Avant de commiter, vérifiez :

- [ ] Aucun import `jakarta.*` ou `io.quarkus.*` dans `domain/`
- [ ] Tous les ports (in/out) sont des interfaces dans `domain/port/`
- [ ] Les use cases sont implémentés dans `application/`
- [ ] Les adapters sont dans `infrastructure/adapter/`
- [ ] Les mappers sont manuels (pas de MapStruct)
- [ ] Les tests du domain sont indépendants de l'infrastructure
