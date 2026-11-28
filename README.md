# Evidencija realizacije projekata - back-end

Node.js + Express + TypeScript + MySQL/MariaDB. Front-end (React) je izgrađen
u folderu `public/` i servira ga Express, pa se cela aplikacija pokreće iz
jednog procesa.

## Preduslovi
- Node.js 18+
- MySQL ili MariaDB server koji radi (npr. modul MySQL iz XAMPP-a; Apache nije potreban)

## Pokretanje
1. `npm install`
2. Kopirati `.env.example` u `.env`
3. Uvesti bazu: `sql/schema.sql`, pa `sql/podaci.sql` (demo podaci).
   phpMyAdmin: kartica Import
4. `npm run dev` ili `npm run build && npm start`
5. Otvoriti http://localhost:3000

## Demo nalozi (lozinka: lozinka123)
- ana.petrovic@example.com
- marko.jovic@example.com
- jelena.nikolic@example.com

## API (JWT: zaglavlje `Authorization: Bearer <token>`)
- POST /api/auth/register, POST /api/auth/login
- GET/POST /api/projekti
- GET/POST /api/projekti/:id/clanovi
- GET/POST /api/projekti/:id/zadaci
- PATCH /api/zadaci/:id (administrator projekta)
- PATCH /api/zadaci/:id/status (dodeljeni član, samo unapred)
