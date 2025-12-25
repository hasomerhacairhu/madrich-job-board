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

## 🚀 Funkciók (MVP + v1.5)

### Madrihok számára
- ✅ Regisztráció és többlépcsős profil létrehozás
- ✅ Madrihi tapasztalatok és képességek megadása
- ✅ **Kettős szerep (v1.5):** Madrih felhasználó létrehozhat munkaadói profilt is
- ✅ **Szerepváltás (v1.5):** Egyszerű váltás madrih és munkaadói szerepek között
- ✅ Állásböngészés szűrési lehetőségekkel
- ✅ Jelentkezés állásokra motivációs levéllel
- ✅ Jelentkezések követése (státusz: elküldve, megtekintve, elfogadva)
- ✅ Értékelések fogadása munkaadóktól

### Munkaadók számára
- ✅ Regisztráció és profil létrehozása
- ✅ **Kettős szerep (v1.5):** Munkaadó felhasználó létrehozhat madrih profilt is
- ✅ Állás hirdetés feladása (ingyenes aktív madrihoknak)
- ✅ **Hirdetés életciklus (v1.5):** Hirdetések automatikusan lejárnak N nap után (tier szerint)
- ✅ **Újraindítási rendszer (v1.5):** Lejárt hirdetések újraindítása (max M alkalom, tier szerint)
- ✅ **Fizetős kiegészítők (v1.4):** Email értesítő, elsőbbségi megjelenés, adomány
- ✅ **Előfizetések (v1.4):** Havi előfizetés korlátlan hirdetéssel
- ✅ Jelentkezők böngészése és profilok megtekintése
- ✅ Jelentkezők kiválasztása (elfogadás/elutasítás)
- ✅ Madrihok értékelése a munka után

### Adminisztrátorok számára
- ✅ Madrih profilok validálása (jóváhagyás/elutasítás)
- ✅ Állás hirdetések validálása
- ✅ Felhasználó kezelés (szerepkörök, státuszok)
- ✅ Platform statisztikák és analitika
- ✅ **Admin-szerkeszthető kategóriák (v1.5):** Minden dropdown érték konfigurálható
- ✅ **Enum externalizáció (v1.5):** Munka kategóriák, skill-ek, régiók, nyelvek szerkeszthetők
- ✅ **Nyelvi kezelés (v1.5):** Új nyelvek hozzáadása, fordítások kezelése
- ✅ **Árképzési konfiguráció (v1.4):** Kiegészítők árazása munkaadói szintenként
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
- **Database:** PostgreSQL 14+ (Azure PostgreSQL Flexible Server)
- **Authentication:** Clerk JWT validation
- **File Storage:** Cloudflare Images (100k kép/hó ingyenes)
- **Email:** Azure Communication Services (500 email/hó ingyenes)

### Infrastructure (Azure + Cloudflare)
- **Frontend Hosting:** Cloudflare Pages (ingyenes, unlimited bandwidth)
- **Backend Hosting:** Azure App Service (Free/B1 tier, Azure kredit)
- **Database:** Azure PostgreSQL Flexible Server (Free tier 12 hó)
- **CI/CD:** GitHub Actions + Cloudflare Pages
- **Monitoring:** Azure Application Insights, Cloudflare Analytics
- **Költség:** **$0-18/hó** (2000 USD Azure kredit/év)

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
│   ├── DEVELOPMENT_ROADMAP.md        # Fejlesztési ütemterv
│   ├── INTERVIEW_QUESTIONS.md        # Tisztázandó kérdések
│   ├── AZURE_CLOUDFLARE_SUMMARY.md   # Infrastruktúra összefoglaló
│   └── CHANGELOG.md                  # Verziótörténet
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
| **[INTERVIEW_QUESTIONS.md](docs/INTERVIEW_QUESTIONS.md)** | Tisztázandó kérdések stakeholdereknek |
| **[AZURE_CLOUDFLARE_SUMMARY.md](docs/AZURE_CLOUDFLARE_SUMMARY.md)** | 🆕 Infrastruktúra összefoglaló (Azure + Cloudflare) |
| **[CHANGELOG.md](docs/CHANGELOG.md)** | Verziótörténet és változások nyomon követése |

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
- 📱 **Mobil app** - iOS és Android natív alkalmazás
- 📊 **Kibővített analitika** - Részletes riportok
- 🌐 **RTL nyelvi támogatás** - Héber és arab nyelvek teljes támogatása
- 🌍 **"Körzetem" funkció** - 10 km sugarú álláskeresés

### Implementált funkciók:
- ✅ **Stripe fizetés** - v1.4 (hirdetés kiegészítők, előfizetések)
- ✅ **Többnyelvűség** - v1.3 (magyar + angol) → v1.5 (korlátlan nyelvek)
- ✅ **Kölcsönös értékelés** - v1.1 (madrih ↔ munkaadó)
- ✅ **Kettős szerep** - v1.5 (madrih + munkaadó egyidejűleg)
- ✅ **Admin konfigurálható platform** - v1.5 (kategóriák, árak, enumok)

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

## 📝 Verziótörténet

**Jelenlegi verzió:** 1.5  
**Utolsó frissítés:** 2025-12-25

Részletes változásokat lásd: [CHANGELOG.md](docs/CHANGELOG.md)

### Legújabb frissítések (v1.5):
- ✅ **Kettős szerep (Dual Role):** Felhasználók lehetnek egyszerre madrih ÉS munkaadó
- ✅ **Szerepváltás:** Header-ben egyszerű váltás a szerepek között
- ✅ **Hirdetés életciklus:** Automatikus lejárat N nap után (munkaadói tier szerint)
- ✅ **Újraindítási rendszer:** Maximum M újraindítás (tier szerint), majd végleges archiválás
- ✅ **Admin-szerkeszthető kategóriák:** Minden dropdown érték konfigurálható az admin felületen
- ✅ **Enum externalizáció:** Munka kategóriák, skill-ek, régiók, nyelvek externalizálva
- ✅ **Teljes nemzetköziesítés:** Korlátlan számú nyelv támogatása (MVP: magyar + angol)
- ✅ **Nyelvi kezelés:** Admin felületen új nyelvek hozzáadása, fordítások kezelése
- ✅ **Ideiglenes veterán auto-transition:** 2 hónap után automatikus váltás végleges veterán státuszra
- ✅ **Availability mező eltávolítva:** Madrih profilból a heti elérhetőség eltávolítva

### Korábbi frissítések (v1.4):
- ✅ **Álláskeresői státusz:** Madrihok be/ki kapcsolhatják az email értesítéseket
- ✅ **Konfigurálható limitek:** Admin állíthatja a jelentkezési limiteket
- ✅ **Hirdetés kiegészítők:** Email értesítő, elsőbbségi megjelenés, adomány
- ✅ **Munkaadói előfizetés:** Havi előfizetés korlátlan hirdetéssel
- ✅ **Munkaadói szintek:** Alap, Előfizető (Plus), Partner, Kedvezményes
- ✅ **Kosár és checkout:** Stripe fizetési integráció
- ✅ **Admin árazási konfiguráció:** Minden ár konfigurálható munkaadói szintenként

### v1.3:
- Interjú válaszok feldolgozása, i18n (magyar + angol)
- Régió szerinti szűrés, GDPR konfiguráció

### v1.2:
- Azure + Cloudflare infrastruktúra, ~$1000-3000/év megtakarítás

### v1.1:
- Facebook OAuth, Kölcsönös értékelés, Admin riportok

---

**Made with ❤️ by Hasomer Hacair**