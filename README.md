# DISYS — Energy Communities (Intermediate Hand-In)

FH Technikum Wien, Distributed Systems, SS2026.
Author: **Luka Condric**, Group C.

This is the **intermediate milestone**. Scope per the Moodle grading schema:

- **REST API** (Spring Boot) with two endpoints, returning static sample data.
- **GUI** (JavaFX) that consumes the REST API.

The remaining components of the full project (Energy Producer, Energy User, Usage Service, Current Percentage Service, RabbitMQ, PostgreSQL) are not part of this submission — they belong to the final hand-in.

## Repository layout

```
.
├─ rest-api/   Spring Boot 3 · Java 21 · Maven · port 8080
└─ gui/        JavaFX 21     · Java 21 · Maven
```

Both projects are independent Maven builds — each can be started on its own.

## Run the REST API

Requires JDK 21 on `PATH`.

```bash
cd rest-api
./mvnw spring-boot:run     # macOS / Linux / Git Bash
mvnw.cmd spring-boot:run   # Windows cmd
```

Smoke test:

```bash
curl http://localhost:8080/energy/current
curl "http://localhost:8080/energy/historical?start=2026-04-19T00:00:00&end=2026-04-20T23:59:59"
```

## Run the GUI

Requires JDK 21 on `PATH` and the REST API running on port 8080.

```bash
cd gui
./mvnw javafx:run          # macOS / Linux / Git Bash
mvnw.cmd javafx:run        # Windows cmd
```

Use the **Load Current** button to see the current hour's community-depletion / grid-portion percentages. Pick a date range and press **Load Historical** to fill the table with historical kWh values.
