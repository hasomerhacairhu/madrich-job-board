# Madrih Job Board Platform

> Összekapcsoljuk a képzett ifjúsági vezetőket (madrihokat) közösségi munkalehetőségekkel

[![Status](https://img.shields.io/badge/Status-Planning-yellow)]()
[![License](https://img.shields.io/badge/License-Private-red)]()

---

## 📋 Projekt Áttekintés

A **Madrih Job Board** egy webalapú platform, amelyet a **Hasomer Hacair** ifjúsági mozgalom üzemeltet. Célja, hogy összekösse a képzett magyar zsidó ifjúsági vezetőket (madrihokat) alkalmi munkalehetőségekkel, elsősorban rendezvények lebonyolításához és programok megvalósításához.

### Küldetés
- 🌟 **Önkéntesség ösztönzése** - Jutalmazza az aktív madrihokat munkalehetőségekkel
- 🤝 **Közösségi felelősségvállalás** - Erősíti a társadalmi elkötelezettséget
- 🎯 **Somer befolyás növelése** - Több területen jelen lenni a közösségben
- ⚡ **Gyors és egyszerű** - Könnyen használható platform mindenkinek

---

## 🚀 Funkciók (MVP)

### Madrihok számára
- ✅ Regisztráció és többlépcsős profil létrehozás
- ✅ Madrihi tapasztalatok és képességek megadása
- ✅ Állásböngészés szűrési lehetőségekkel
- ✅ Jelentkezés állásokra motivációs levéllel
- ✅ Jelentkezések követése (státusz: elküldve, megtekintve, elfogadva)
- ✅ Értékelések fogadása munkaadóktól

### Munkaadók számára
- ✅ Regisztráció és profil létrehozása
- ✅ Állás hirdetés feladása (ingyenes aktív madrihoknak)
- ✅ Jelentkezők böngészése és profilok megtekintése
- ✅ Jelentkezők kiválasztása (elfogadás/elutasítás)
- ✅ Madrihok értékelése a munka után

### Adminisztrátorok számára
- ✅ Madrih profilok validálása (jóváhagyás/elutasítás)
- ✅ Állás hirdetések validálása
- ✅ Felhasználó kezelés (szerepkörök, státuszok)
- ✅ Platform statisztikák és analitika
- ✅ Manuális összekapcsolások szükség esetén

---

## 🛠️ Technológiai Stack

### Frontend
- **Framework:** React 18+ (TypeScript)
- **Build Tool:** Vite
- **UI Library:** Tailwind CSS + shadcn/ui
- **State Management:** Zustand + TanStack Query
- **Routing:** React Router v6
- **Authentication:** Clerk
- **Forms:** React Hook Form + Zod

### Backend
- **CMS:** Strapi v4 (Headless CMS)
- **Runtime:** Node.js 18+ (TypeScript)
- **Database:** PostgreSQL 14+
- **Authentication:** Clerk JWT validation
- **File Storage:** Cloudinary
- **Email:** Resend / SendGrid

### Infrastructure
- **Frontend Hosting:** Vercel
- **Backend Hosting:** Railway / Render
- **Database:** Railway PostgreSQL / Neon
- **CI/CD:** GitHub Actions
- **Monitoring:** Sentry, UptimeRobot

---

## 📁 Projekt Struktúra

```
madrich-job-board/
├── frontend/              # React + Vite frontend
│   ├── src/
│   │   ├── components/    # Újrafelhasználható komponensek
│   │   ├── features/      # Feature-based modulok (auth, madrih, jobs, stb.)
│   │   ├── pages/         # Oldal komponensek
│   │   ├── hooks/         # Custom hooks
│   │   ├── lib/           # Utilities, API client
│   │   └── types/         # TypeScript típusok
│   └── package.json
├── backend/              # Strapi backend
│   ├── src/
│   │   ├── api/          # Content types (madrih, job-listing, application, stb.)
│   │   ├── middlewares/  # Custom middlewares (Clerk auth)
│   │   └── extensions/   # Core extensions
│   └── package.json
├── docs/                 # Dokumentáció
│   ├── PRD.md                        # Product Requirements
│   ├── TECHNICAL_ARCHITECTURE.md     # Technikai architektúra
│   ├── DATA_MODEL_API.md             # Adatmodell és API specifikáció
│   ├── USER_FLOWS_WIREFRAMES.md      # User flow-k és wireframe-ek
│   ├── AI_AGENT_PROMPT.md            # AI fejlesztési útmutató
│   └── DEVELOPMENT_ROADMAP.md        # Fejlesztési roadmap
└── README.md             # Ez a fájl
```

---

## 📚 Dokumentáció

A projekt részletes dokumentációja a `docs/` mappában található:

| Dokumentum | Leírás |
|------------|--------|
| **[PRD.md](docs/PRD.md)** | Product Requirements Document - Funkciók, user story-k, üzleti célok |
| **[TECHNICAL_ARCHITECTURE.md](docs/TECHNICAL_ARCHITECTURE.md)** | Technikai architektúra, tech stack, deployment stratégia |
| **[DATA_MODEL_API.md](docs/DATA_MODEL_API.md)** | Adatmodell, API endpoints, validációs szabályok |
| **[USER_FLOWS_WIREFRAMES.md](docs/USER_FLOWS_WIREFRAMES.md)** | User journey-k, wireframe leírások, design system |
| **[AI_AGENT_PROMPT.md](docs/AI_AGENT_PROMPT.md)** | AI-alapú fejlesztéshez szóló prompt és útmutató |
| **[DEVELOPMENT_ROADMAP.md](docs/DEVELOPMENT_ROADMAP.md)** | Fejlesztési fázisok, ütemterv, költségbecslés |

---

## 🎯 Fejlesztési Fázisok

### Fázis 0: Setup (1 hét)
- Projekt inicializáció, infrastruktúra setup
- External services (Clerk, Cloudinary, Resend)
- Design finalizálás Figma-ban

### Fázis 1: Core Infrastructure (2 hét)
- Strapi backend + PostgreSQL
- Clerk authentication integráció
- React frontend alapok + layout

### Fázis 2: Madrih Features (3 hét)
- Onboarding wizard (5 lépés)
- Profil kezelés
- Állásböngészés és jelentkezés
- Madrih dashboard és galéria

### Fázis 3: Employer Features (2 hét)
- Állás feladás (multi-step form)
- Employer dashboard
- Jelentkezők kezelése
- Értékelési rendszer

### Fázis 4: Admin Features (1.5 hét)
- Admin dashboard
- Profil és állás validáció
- Felhasználó kezelés
- Statisztikák és analitika

### Fázis 5: Testing & Launch (1.5 hét)
- Manual és automated testing
- Bug fixing és polishing
- Deployment (Vercel + Railway)
- Beta testing és launch

**Összesen: 11 hét (MVP)**

---

## 💡 Kezdés

### Előfeltételek
- Node.js 18+
- PostgreSQL 14+
- Git
- Clerk account (authentication)
- Cloudinary account (image storage)
- Resend/SendGrid account (email)

### Fejlesztői környezet setup

1. **Repository klónozása:**
   ```bash
   git clone https://github.com/hasomerhacairhu/madrich-job-board.git
   cd madrich-job-board
   ```

2. **Backend setup:**
   ```bash
   cd backend
   npm install
   cp .env.example .env
   # Szerkeszd az .env fájlt (DB credentials, Clerk keys, stb.)
   npm run develop
   ```

3. **Frontend setup:**
   ```bash
   cd frontend
   npm install
   cp .env.example .env
   # Szerkeszd az .env fájlt (API URL, Clerk keys)
   npm run dev
   ```

4. **Database seeding (Strapi admin-ből):**
   - Hozz létre egy admin felhasználót: http://localhost:1337/admin
   - Import skill data (seed script futtatása)

5. **Alkalmazás elérése:**
   - Frontend: http://localhost:5173
   - Backend Admin: http://localhost:1337/admin
   - API: http://localhost:1337/api

---

## 👥 Csapat

- **Product Owner:** Hasomer Hacair Leadership
- **Tech Lead:** [TBD]
- **Full-stack Developer(s):** [TBD]
- **UX/UI Designer:** [TBD]
- **Community Manager:** [TBD]

---

## 📈 Siker Metrikák (MVP)

### 1. hónap után:
- 150+ regisztrált madrih
- 30+ munkaadó
- 50+ aktív állás
- 20+ sikeres match (elfogadott jelentkezés)

### 3. hónap után:
- 300+ regisztrált madrih
- 75+ munkaadó
- 100+ aktív állás
- 100+ sikeres match
- 4.5+/5.0 átlagos értékelés

---

## 🔮 Jövőbeli Fejlesztések (Post-MVP)

- 💬 **In-app chat** - Valós idejű üzenetküldés
- 🔍 **AI-alapú matching** - Automatikus állás ajánlások
- 💳 **Fizetési integráció** - Stripe/PayPal állás feladási díjakhoz
- 📱 **Mobil app** - iOS és Android natív alkalmazás
- 🌐 **Többnyelvűség** - Angol verzió
- 📊 **Kibővített analitika** - Részletes riportok
- ⭐ **Kölcsönös értékelés** - Madrihok is értékelhetik a munkaadókat

---

## 🤝 Hozzájárulás

Ez egy privát projekt, amit a Hasomer Hacair üzemeltet. Külső közreműködők jelenleg nem járulhatnak hozzá.

---

## 📄 Licenc

**Private** - Minden jog fenntartva a Hasomer Hacair számára.

---

## 📞 Kapcsolat

- **Email:** [email@hasomer.hu]
- **Website:** [https://hasomer.hu]
- **Facebook:** [Hasomer Hacair Facebook oldal]
- **Instagram:** [Hasomer Hacair Instagram]

---

## 🙏 Köszönetnyilvánítás

Köszönjük az összes madrihnak, aki évek óta önzetlenül dolgozik a közösségért. Ez a platform nektek szól! 💙

---

**Made with ❤️ by Hasomer Hacair**