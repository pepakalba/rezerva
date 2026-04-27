# FitRezerva – rezervační systém pro posilovnu

Plnohodnotnější Next.js aplikace připravená pro Vercel. Není v ní žádný demo uživatel ani demo rezervace. První zaregistrovaný účet se automaticky nastaví jako administrátor.

## Funkce

- Registrace a přihlášení uživatelů
- Hesla ukládaná jako bcrypt hash
- Session v HTTP-only cookie přes JWT
- Role: ADMIN, TRAINER, MEMBER
- Měsíční kalendář obsazenosti
- Detail dne po hodinách
- Rezervace s poznámkou k tréninku
- Schvalování rezervací členů
- Správa členů, rolí a blokace účtu
- Nastavení kapacity, otevírací doby, denního limitu a storno limitu
- PostgreSQL databáze přes Prisma

## Lokální spuštění

```bash
npm install
cp .env.example .env
```

Do `.env` doplň `DATABASE_URL` a `JWT_SECRET`.

```bash
npx prisma migrate dev
npm run dev
```

Aplikace poběží na `http://localhost:3000`.

## Nasazení na Vercel

1. Nahraj projekt do GitHub repozitáře.
2. Ve Vercelu vytvoř nový projekt z tohoto repozitáře.
3. Připoj PostgreSQL databázi a nastav proměnné prostředí:
   - `DATABASE_URL`
   - `JWT_SECRET`
4. V lokálním počítači nebo přes Vercel CLI spusť migrace proti produkční databázi:

```bash
npx prisma migrate deploy
```

5. Deployni projekt.

Build command je v `package.json` nastavený jako:

```bash
prisma generate && next build
```

## První spuštění

Po otevření webu klikni na Registrace a vytvoř první účet. Protože databáze bude prázdná, tento účet dostane roli ADMIN. Další účty budou MEMBER.

## Důležité

- V produkci použij dlouhý náhodný `JWT_SECRET`, minimálně 32 znaků.
- `.env` nikdy nenahrávej do GitHubu.
- Pro platební bránu, SMS a e-mailové notifikace je připravený základ, ale nejsou napojené na konkrétní službu.
