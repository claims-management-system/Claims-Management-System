# Backend — Claims Management System

Kurz: Dieses Verzeichnis enthält das Java Spring Boot Backend der Claims Management Anwendung.

## Übersicht
- Technologie: Java 17, Spring Boot (Web, Actuator)
- Build-Tool: Maven
- Zweck: REST‑API, Domänenlogik, Authentifizierung und Persistenz (verwendet PostgreSQL in der Entwicklungsumgebung)

## Voraussetzungen
- Java 17 (oder kompatible JDK 17+-Installation)
- Maven
- Für lokale DB: Docker & docker-compose (optional, siehe `../databases`)

## Schnellstart (PowerShell)
1) Projekt bauen:

```powershell
cd backend
mvn clean package
```

2) Anwendung starten (Entwicklung):

```powershell
# Variante A: spring-boot:run (schnell zum Entwickeln)
mvn spring-boot:run

# Variante B: aus dem erzeugten JAR
java -jar target/claims-backend-0.0.1-SNAPSHOT.jar
```

3) Smoke-Test (Health‑Endpoint):

```powershell
Invoke-RestMethod http://localhost:8080/api/health
```

Erwartete Antwort: JSON mit { "status": "UP" } (oder ähnliches).

## Konfiguration
Konfigurationen liegen in `src/main/resources/application.properties`.
Wichtige Einträge (Beispiel):

```
server.port=8080
spring.datasource.url=jdbc:postgresql://localhost:5432/claims_db
spring.datasource.username=claims_user
spring.datasource.password=claims_pass
management.endpoints.web.exposure.include=health,info
```

Für die lokale Entwicklung empfehlen wir, die Datenbank-Umgebungsvariablen aus `../databases/.env` zu verwenden oder eine lokale Postgres‑Instanz via Docker zu starten (siehe `../databases/docker-compose.yml`).

## Docker (optional)
Du kannst das Backend containerisieren (empfohlen für CI/Deployment). Ein minimaler Dockerfile ist im Repo sinnvoll:
- Baue das JAR mit Maven
- Erzeuge ein schlankes Run‑Image mit `openjdk:17-jdk` oder ähnlichem

## Tests
- Unit- und Integrationstests laufen mit Maven:

```powershell
mvn test
```

## Nützliche Hinweise
- Wenn das Frontend lokal auf Port 5173 läuft und API‑Aufrufe an `/api` erwartet werden, richte im Frontend einen Proxy ein oder passe die Basis-URL an.
- Sensible Konfigurationen (Passwörter, Credentials) niemals im Git commiten — nutze `.env` oder ein Secrets-Management.

---

Bei Bedarf kann ich zusätzlich eine `Dockerfile` und ein Beispiel `application-{dev}.properties` anlegen. Wenn du möchtest, schreibe ich auch die genauen Maven-Koordinaten (GroupId/ArtifactId) ins `pom.xml`.
