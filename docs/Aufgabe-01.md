# Aufgabe 01: Projekt und Maven-Build verstehen

## Module

| Modul                 | Rolle                                                      |
| --------------------- | ---------------------------------------------------------- |
| `bugtracker` (Root)   | Parent: fasst die Module zusammen, baut selbst keinen Code |
| `TicketManagement3`   | Microservice für Tickets                                   |
| `UserManagement3`     | Microservice für Personen                                  |
| `ApplicationCatalog3` | Microservice für Applikationen                             |
| `eureka-server`       | Service Registry: hier melden sich die Services an         |
| `api-gateway`         | Zentraler Eingang, leitet Anfragen an die Services weiter  |

## Übersicht

| Modul               | artifactId          | packaging | parent                       | Spring Boot | Port         | spring.application.name       |
| ------------------- | ------------------- | --------- | ---------------------------- | ----------- | ------------ | ----------------------------- |
| Root                | `bugtracker`        | pom       | `spring-boot-starter-parent` | **3.1.5**   | –            | –                             |
| TicketManagement3   | `TicketManagement3` | jar       | `spring-boot-starter-parent` | 3.3.3       | 0 (zufällig) | `ticket-management-service`   |
| UserManagement3     | `UserManagement3`   | jar       | `spring-boot-starter-parent` | 3.3.3       | 0 (zufällig) | `user-management-service`     |
| ApplicationCatalog3 | `bugtracker`        | jar       | `spring-boot-starter-parent` | 3.3.3       | 0 (zufällig) | `application-catalog-service` |
| eureka-server       | `eureka-server`     | jar       | `spring-boot-starter-parent` | 3.3.3       | 8761         | nicht gesetzt                 |
| api-gateway         | `api-gateway`       | jar       | `spring-boot-starter-parent` | 3.3.3       | 8080         | `api-gateway`                 |

## Die pom.xml lesen

| Element      | Bedeutung                                                             | Beispiel (Root)              |
| ------------ | --------------------------------------------------------------------- | ---------------------------- |
| `groupId`    | Organisation bzw. Namensraum                                          | `ch.clip`                    |
| `artifactId` | Name des Projekts                                                     | `bugtracker`                 |
| `version`    | Version, `SNAPSHOT` = noch in Entwicklung                             | `0.0.1-SNAPSHOT`             |
| `packaging`  | Was gebaut wird: `jar` (Standard) oder `pom` (nur Klammer für Module) | `pom`                        |
| `parent`     | POM, von der Einstellungen und Versionen geerbt werden                | `spring-boot-starter-parent` |

## Unstimmigkeiten im Build

1. **`eureka-server` fehlt** in den `<modules>` des Parents. Ein Build im Root baut ihn nicht.
2. **Kein Modul nutzt den eigenen Parent** `ch.clip:bugtracker`. Alle (auch `ApplicationCatalog3`) erben direkt von `spring-boot-starter-parent`.
3. **Zwei Spring-Boot-Versionen:** Parent 3.1.5, Module 3.3.3.
4. **`spring-boot-starter-actuator` ist im Parent doppelt** deklariert. Maven warnt: `duplicate declaration`.

## Vorgehen

### 1. Versionen prüfen

```bash
java -version   # 17.0.21 (Temurin)
mvn -v          # 3.9.12
```

![Java- und Maven-Version](images/01-versionen.png)

### 2. Bauen (in jedem Modul)

```bash
./mvnw clean package
```

Alle Builds und Tests waren erfolgreich.

| Modul               | JAR in `target/`                       | Grösse |
| ------------------- | -------------------------------------- | ------ |
| TicketManagement3   | `TicketManagement3-0.0.1-SNAPSHOT.jar` | 83 MB  |
| UserManagement3     | `UserManagement3-0.0.1-SNAPSHOT.jar`   | 75 MB  |
| ApplicationCatalog3 | `bugtracker-0.0.1-SNAPSHOT.jar`        | 74 MB  |
| eureka-server       | `eureka-server-0.0.1-SNAPSHOT.jar`     | 54 MB  |
| api-gateway         | `api-gateway-0.0.1-SNAPSHOT.jar`       | 50 MB  |

![Erfolgreicher Build](images/01-build.png)

### 3. Abhängigkeiten anzeigen (in jedem Modul)

```bash
./mvnw -B dependency:tree > ../docs/tree-<modul>.txt
```

Ergebnisse: [TicketManagement3](tree-TicketManagement3.txt), [UserManagement3](tree-UserManagement3.txt), [ApplicationCatalog3](tree-ApplicationCatalog3.txt), [eureka-server](tree-eureka-server.txt), [api-gateway](tree-api-gateway.txt)

## Gemeinsame Abhängigkeiten der drei Microservices

**153 Abhängigkeiten** sind in allen drei identisch (gleiche Version, inkl. transitive). Davon sind **6 direkt** in jeder `pom.xml` deklariert. Diese gehören in eine gemeinsame Konfiguration:

- `spring-boot-starter-actuator`
- `spring-boot-starter-data-jpa`
- `spring-boot-starter-data-rest`
- `spring-boot-starter-test`
- `spring-cloud-starter-netflix-eureka-client`
- `h2`

## Commits

![Commits auf GitHub](images/01-commits.png)
