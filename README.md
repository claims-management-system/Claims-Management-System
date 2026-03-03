# Claims Management System (CMS)

## 📌 Projektübersicht

**Claims Management System** ist eine Webanwendung für eine Versicherung, in der Kunden Schäden melden und Mitarbeiter diese bearbeiten können.  
Das Projekt zeigt:

- Rollen- und Rechtekonzepte (Customer / Employee)  
- Status-Workflow für Schadenfälle  
- Saubere Layer-Architektur (Controller → Service → Repository → Entity)  
- Verwendung moderner Technologien wie Spring Boot, React, JWT und Docker  

Dieses Projekt ist für Studenten konzipiert, die in **2–3 Wochen** ein praxisnahes Fullstack-Projekt umsetzen wollen.

---

## 🏗️ Technologien

**Backend:**
- Java 17  
- Spring Boot  
- Spring Security (JWT)  
- PostgreSQL  
- Maven  
- Docker  

**Frontend:**
- React  
- TypeScript  
- Axios / Fetch  
- React Router  

**Tools / Infrastruktur:**
- Docker Compose (Backend + PostgreSQL + Frontend)  
- Swagger / OpenAPI (optional für API-Dokumentation)  
- Git & GitHub (Versionierung)

---

## 👥 Rollen & Rechte

| Rolle      | Zugriff / Funktionen                                                                 |
|-----------|-------------------------------------------------------------------------------------|
| CUSTOMER  | Schaden erstellen, eigene Schäden einsehen, eigenen Schaden bearbeiten (nur wenn Status = NEW) |
| EMPLOYEE  | Alle Schäden einsehen, Schaden zuweisen, Status ändern, Notizen hinzufügen           |

---

## 🔄 Status-Workflow

| Status      | Beschreibung                                      |
|------------|--------------------------------------------------|
| NEW        | Schaden wurde erstellt                            |
| IN_REVIEW  | Schaden wird geprüft                              |
| APPROVED   | Schaden wurde genehmigt                           |
| REJECTED   | Schaden wurde abgelehnt                           |

**Regeln:**
- Nur EMPLOYEE darf Status ändern  
- Statuswechsel: NEW → IN_REVIEW → APPROVED/REJECTED  
- Genehmigte oder abgelehnte Schäden sind nicht mehr editierbar  

---

## 🗄️ Datenbankmodell

### User
- `id`: Long  
- `firstName`: String  
- `lastName`: String  
- `email`: String (unique)  
- `password`: String (hashed)  
- `role`: Enum (CUSTOMER / EMPLOYEE)  
- `createdAt`: Timestamp  

### Claim
- `id`: Long  
- `title`: String  
- `description`: String  
- `damageDate`: Date  
- `amount`: BigDecimal  
- `status`: Enum  
- `createdAt`: Timestamp  
- `updatedAt`: Timestamp  
- `customer_id`: FK → User  
- `assignedEmployee_id`: FK → User (nullable)  

### ClaimNote (optional)
- `id`: Long  
- `text`: String  
- `createdAt`: Timestamp  
- `claim_id`: FK → Claim  
- `employee_id`: FK → User  

---

## 🔧 Backend Endpoints

### Auth
- `POST /api/auth/register` → Registrierung  
- `POST /api/auth/login` → Login  

### Claims
- `POST /api/claims` → Schaden erstellen  
- `GET /api/claims/my` → Eigene Schäden  
- `GET /api/claims` → Alle Schäden (EMPLOYEE)  
- `GET /api/claims/{id}` → Schaden Details  
- `PUT /api/claims/{id}/assign` → Schaden zuweisen (EMPLOYEE)  
- `PUT /api/claims/{id}/status` → Status ändern (EMPLOYEE)  
- `POST /api/claims/{id}/notes` → Notiz hinzufügen (EMPLOYEE)  

---

## 🖥️ Frontend-Seiten

- Login / Registrierung  
- Dashboard (CUSTOMER: eigene Schäden, EMPLOYEE: alle Schäden)  
- Schaden erstellen  
- Schaden Detailansicht  
- Status ändern (EMPLOYEE)  
- Notizen hinzufügen (EMPLOYEE)  

---

## 🗓️ Entwicklungsplan (2–3 Wochen)

### Woche 1
- Datenbankmodell & Entities  
- Spring Boot Grundstruktur  
- Auth & JWT  
- Claim CRUD  
- Status-Workflow  

### Woche 2
- Frontend Grundstruktur  
- Login / Registrierung  
- Dashboard & Tabellen  
- Formular zur Schadenmeldung  
- Rollenbasierte Darstellung  

### Woche 3
- Tests (Unit + Integration)  
- Docker Compose Setup  
- Logging / Swagger  
- Refactoring & README  
- Präsentation / Architekturdiagramm  

---

## ⚡ Hinweise

- Fokus liegt auf **Clean Code & nachvollziehbarer Architektur**  
- Keine Microservices  
- Kein Kubernetes  
- Kein externes Payment oder externe Services  

---

## 👨‍💻 Teamrollen (3 Personen)

| Person | Verantwortung |
|--------|----------------|
| 1      | Backend + Security + Status-Workflow |
| 2      | Frontend + State Management + UI |
| 3      | Datenbank + Tests + Docker + Integration |

---

## 💬 Bewerbungsgespräch

Ihr könnt hervorheben:

- Umsetzung eines **Status-Workflows mit Rollen- und Rechteprüfung**  
- Saubere Trennung von Controller, Service, Repository  
- Integrationstests & Unit-Tests  
- Docker-Setup zur lokalen Entwicklung  
- Nutzung von JWT Auth & Spring Security  
