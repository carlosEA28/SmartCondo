# SmartCondo

A system for managing condominiums. Handle everything in one place: payments, reservations, visitors, and announcements.

## Features

- Dashboard with an overview of the condominium
- Resident registration
- Payment reminders by email and SMS (7 days in advance)
- Overdue payment notifications (1 day after the due date)
- Reservations for common areas (barbecue area, event room, etc.)
- Visitor registration
- Gate entry and exit tracking
- Announcements from the building manager
- Payment and reservation history

## Technologies

- PostgreSQL 16 (database)
- Docker Compose (to run the database)

## Getting Started

1. Start the database:
```bash
docker compose up -d
```

2. Connect to PostgreSQL using:
   - Host: `localhost:5432`
   - User: `postgres`
   - Password: `postgres`
   - Database: `smartcondo`

3. Create the first admin user by running the following SQL in the database:
```sql
INSERT INTO "Usuario" (id, nome, email, senha, telefone, status, tipo)
VALUES (
  gen_random_uuid(),
  'Administrator',
  'admin@smartcondo.com',
  'senha123',
  '(11) 99999-9999',
  'ATIVO',
  'ADMINISTRADOR'
);
```

4. Sign in to the system with email `admin@smartcondo.com` and password `senha123`.

## Project Structure

```
smartCondo/
├── docs/
│   ├── 01-Introducao.md
│   ├── 02-Requisitos.md
│   ├── requisitos.md
│   ├── DER-fisico.png
│   ├── caso-de-uso.png
│   ├── classe.png
│   ├── diagrama-atividade.png
│   └── diagram-atividade-cadastro-visitante.png
├── database/
│   └── schema.sql
├── docker-compose.yml
└── README.md
```

## Database

The database has 8 tables:

| Table | What it stores |
|---|---|
| `Apartamento` | Units (number and building) |
| `Usuario` | System users (resident, doorman, building manager) |
| `Pagamento` | Condominium fees |
| `AreaComum` | Areas available for reservation (event room, barbecue area, etc.) |
| `Reserva` | Who reserved which area and when |
| `Visitante` | Visitor details |
| `Visita` | Gate entry and exit records |
| `Comunicado` | Announcements from the building manager |

## Diagrams

### ERD (Entity-Relationship Diagram)

![ERD](docs/DER.png)

### Use Case

![Use Case](docs/caso-de-uso.png)

### Class Diagram

![Class Diagram](docs/classe.png)

### Activity Diagram — Reservation

![Reservation Activity](docs/diagrama-atividade.png)

### Activity Diagram — Visitor Registration

![Visitor Registration Activity](docs/diagram-atividade-cadastro-visitante.png)

## Documentation

- [Introduction](docs/01-Introducao.md) — What the project is
- [Requirements](docs/02-Requisitos.md) — What the system needs to do
- [Original requirements](docs/requisitos.md) — Initial list of requirements
