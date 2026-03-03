# Databases — Claims Management System (lokale Entwicklung)

Kurz: Enthält Konfigurationen und Hilfsdateien zur lokalen Entwicklung der Datenbank (PostgreSQL).

## Übersicht
- Zweck: Lokale Entwicklungsdatenbank, Migrations- und Seed-Skripte, Beispiel‑Docker‑Compose für Postgres
- Empfohlene DB: PostgreSQL (Image: postgres:15)

## Dateien in diesem Ordner
- `docker-compose.yml` — definiert den lokalen Postgres‑Service
- `.env.example` — Beispiel Umgebungsvariablen (kopieren zu `.env` und anpassen)
- ggf. `migrations/` und `seed/` für SQL‑Skripte

## Schnellstart (PowerShell)
1) Kopiere die Beispiel‑Env und passe Werte an:

```powershell
cd databases
Copy-Item .env.example .env
# und bearbeite .env falls nötig
```

2) Starte die DB mit Docker Compose:

```powershell
docker compose up -d
```

3) Prüfe den Status:

```powershell
docker compose ps
```

4) Verbinde dich (Beispiel mit psql):

```powershell
# vorausgesetzt psql ist installiert
psql "host=localhost port=5432 user=claims_user password=claims_pass dbname=claims_db"
```

## Beispiel `.env.example`
```
POSTGRES_USER=claims_user
POSTGRES_PASSWORD=claims_pass
POSTGRES_DB=claims_db
POSTGRES_PORT=5432
```

## docker-compose.yml (Kurzbeschreibung)
- Legt einen Service `postgres` an, mappt Port 5432 und benutzt ein benanntes Volume `pgdata`.
- Nutze `docker compose logs -f postgres` zum Debuggen.

## Hinweise
- Daten im benannten Volume bleiben zwischen Neustarts erhalten; lösche das Volume nur, wenn du die Daten entfernen willst.
- Falls du DB‑Migrations-Tooling (Flyway/Liquibase) nutzt, lege Migrationsskripte in `migrations/` ab und mounte sie in den Container oder führe sie über das Backend beim Start aus.

---

Wenn du möchtest, lege ich jetzt `.env.example` und `docker-compose.yml` mit den konkreten Inhalten an und teste `docker compose config` für dich.
