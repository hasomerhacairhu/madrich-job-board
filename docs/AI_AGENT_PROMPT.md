# AI Agent Development Prompt
## Madrih Job Board Platform

**Project Name:** Madrih Job Board  
**Version:** 1.5  
**Last Updated:** 2025-12-25

---

## 1. Project Context & Mission

You are an expert AI software engineer tasked with building the **Madrih Job Board**, a web platform that connects Jewish youth leaders (madrichim) with temporary job opportunities within the Jewish community in Hungary. The platform is operated by the Hasomer Hacair youth movement with the mission to:

1. **Promote volunteering** among young Jewish leaders
2. **Reward active madrichim** with job opportunities
3. **Strengthen community responsibility** among Jewish youth
4. **Increase Hasomer Hacair's visibility and influence**

### Key Business Context
- **Target users:** 
  - Primary: Active madrichim (16-25 years old, volunteers)
  - Secondary: Employers (individuals, organizations, businesses)
  - Tertiary: Admins (Hasomer Hacair staff)
- **Core value proposition:** Active madrichim get free job postings; platform incentivizes volunteering
- **Monetization (post-MVP):** Job postings for non-active madrichim will be paid

---

## 2. Technology Stack

### Frontend
- **Framework:** React 18+ with TypeScript
- **Build tool:** Vite
- **Routing:** React Router v6
- **State management:** 
  - Zustand (global UI state)
  - TanStack Query / React Query (server state)
- **UI Framework:** Tailwind CSS + shadcn/ui components
- **Forms:** React Hook Form + Zod validation
- **Authentication:** Clerk (@clerk/clerk-react)
- **HTTP Client:** Axios
- **Icons:** Lucide React

### Backend
- **CMS:** Strapi v4 (Headless CMS)
- **Runtime:** Node.js 18+
- **Language:** TypeScript
- **Database:** PostgreSQL 14+ (Azure PostgreSQL Flexible Server)
- **Authentication:** Clerk JWT validation (custom middleware)
- **File storage:** Cloudflare Images (100k kép/hó ingyenes)
- **Email:** Azure Communication Services (500 email/hó ingyenes)

### Infrastructure
- **Frontend hosting:** Cloudflare Pages (ingyenes, unlimited bandwidth)
- **Backend hosting:** Azure App Service (Free/B1 tier, Azure kredit)
- **Database:** Azure PostgreSQL Flexible Server (Free tier 12 hó, Azure kredit)
- **CI/CD:** GitHub Actions + Cloudflare Pages
- **Monitoring:** Azure Application Insights + Cloudflare Analytics
- **Költségkeret:** 2000 USD/év Azure kredit, Cloudflare ingyenes tier

---

## 3. Project Structure

```
madrich-job-board/
├── frontend/              # React + Vite frontend
│   ├── src/
│   │   ├── components/    # Reusable UI components
│   │   │   ├── ui/       # shadcn/ui components
│   │   │   ├── layout/   # Layout components
│   │   │   ├── forms/    # Form components
│   │   │   └── shared/   # Shared components
│   │   ├── features/     # Feature-based modules
│   │   │   ├── auth/
│   │   │   ├── madrih/
│   │   │   ├── jobs/
│   │   │   ├── employer/
│   │   │   └── admin/
│   │   ├── hooks/        # Custom hooks
│   │   ├── lib/          # Utilities, API client
│   │   ├── pages/        # Page components
│   │   ├── routes/       # Route configuration
│   │   ├── stores/       # Zustand stores
│   │   ├── types/        # TypeScript types
│   │   └── styles/       # Global styles
│   ├── public/
│   └── package.json
├── backend/              # Strapi backend
│   ├── config/          # Configuration files
│   ├── src/
│   │   ├── api/         # Content types & APIs
│   │   │   ├── madrih/
│   │   │   ├── job-listing/
│   │   │   ├── application/
│   │   │   ├── employer/
│   │   │   ├── rating/
│   │   │   └── skill/
│   │   ├── extensions/  # Core extensions
│   │   ├── middlewares/ # Custom middlewares
│   │   └── plugins/     # Custom plugins
│   ├── types/
│   └── package.json
├── docs/                # Documentation
│   ├── PRD.md
│   ├── TECHNICAL_ARCHITECTURE.md
│   ├── DATA_MODEL_API.md
│   ├── USER_FLOWS_WIREFRAMES.md
│   └── AI_AGENT_PROMPT.md (this file)
└── README.md
```

---

## 4. Core Data Models (Reference)

### Key Entities

**User (Clerk + Strapi)**
- Clerk manages authentication
- Strapi stores: `clerkId`, `email`, `role` (madrih/employer/admin)
- One-to-one relation with `MadrihProfile` or `EmployerProfile`

**Madrih Profile**
- Fields: name, phone, profilePicture, bio, status, trainingYear, trainingPlace, activeYears, strengths (skills), civilSkills, languages
- Status enum: `not-madrih`, `trainee`, `active`, `veteran-temp`, `veteran`
- Validation: `isProfileComplete`, `isValidated` (admin approval)
- Relations: applications, ratings

**Employer**
- Fields: type (individual/organization/business), companyName, contactPerson, phone, description, website, logo, address
- Relations: jobListings, ratingsGiven

**Job Listing**
- Fields: title, description, category, jobType, dates, duration, location, isRemote, compensation, requiredSkills, requiredLanguages, visibility (active-only/all), contactInfo
- Status: `draft`, `pending`, `active`, `closed`, `expired`, `rejected`
- Validation: admin approval required
- Relations: applications, employer

**Application**
- Fields: coverLetter, status, timestamps (appliedAt, viewedAt, respondedAt), employerNotes
- Status: `submitted`, `viewed`, `shortlisted`, `accepted`, `rejected`
- Relations: madrih, jobListing

**Rating**
- Fields: rating (1-5 stars), review, wouldRecommend, categoryRatings
- Relations: madrih, employer, jobListing

**Skill (Reference data)**
- Predefined skills (leadership, programming, sports, arts, music, etc.)
- Many-to-many with Madrih and JobListing

**Detailed schemas:** See `docs/DATA_MODEL_API.md`

---

## 5. API Endpoints Overview

### Public Endpoints
- `GET /api/madrichim/public` - Madrih gallery (validated profiles)
- `GET /api/madrichim/public/:id` - Public profile detail
- `GET /api/job-listings/public` - Public job listings
- `GET /api/job-listings/public/:id` - Job detail
- `GET /api/skills` - All skills (reference data)

### Madrih Endpoints (Auth required)
- `GET /api/madrichim/me` - Own profile
- `PUT /api/madrichim/me` - Update profile
- `POST /api/applications` - Apply to job
- `GET /api/applications/me` - My applications

### Employer Endpoints (Auth required)
- `GET /api/employers/me` - Own profile
- `POST /api/job-listings` - Create job listing
- `PUT /api/job-listings/:id` - Update job
- `GET /api/job-listings/my` - My job listings
- `GET /api/job-listings/:id/applications` - Applicants
- `PUT /api/applications/:id/status` - Update application status
- `POST /api/ratings` - Rate madrih

### Admin Endpoints (Auth required)
- `GET /api/admin/stats` - Platform statistics
- `GET /api/admin/madrichim/pending` - Pending validations
- `PUT /api/admin/madrichim/:id/validate` - Approve profile
- `PUT /api/admin/madrichim/:id/reject` - Reject profile
- `GET /api/admin/job-listings/pending` - Pending job validations
- `PUT /api/admin/job-listings/:id/validate` - Approve job
- `PUT /api/admin/job-listings/:id/reject` - Reject job

**Detailed API specs:** See `docs/DATA_MODEL_API.md`

---

## 6. Critical Business Logic Rules

### 6.1 Madrih Státusz és Hitelesítés
- **Aktív státusz hitelesítése:**
  - Adminisztrátor személyesen hitelesíti (kapcsolatfelvétel a madrihhal vagy szervezettel)
  - Félévenként automatikus státusz lejárat
  - 14 nappal lejárat előtt: első email figyelmeztetés
  - 7 nappal lejárat előtt: második email figyelmeztetés
  - Lejáratkor: automatikus "Veterán (ideiglenes)" státusz
  - Újrahitelesítés: csak admin-al való személyes kapcsolatfelvétellel

### 6.2 Jelentkezési Limitek Státusz Szerint (Admin konfigurálható)
- **Még nem madrih**: Maximum X aktív jelentkezés (alapértelmezett: 1)
- **Képzős**: Maximum X aktív jelentkezés (alapértelmezett: 3)
- **Aktív**: Maximum X aktív jelentkezés (alapértelmezett: korlátlan)
- **Veterán (ideiglenes)**: Maximum X aktív jelentkezés (alapértelmezett: 3)
- **Veterán**: Maximum X aktív jelentkezés (alapértelmezett: 3)

**Aktív jelentkezés:** SUBMITTED, VIEWED, SHORTLISTED, vagy ACCEPTED státuszban lévő jelentkezés
**Admin beállítások:** Platform Settings > Madrih Limits

### 6.3 Álláskeresői Státusz
- **Madrih profilban:** `isJobSeeking` boolean mező (alapértelmezett: true)
- **Ha true:** Kap email értesítéseket új állásokról (heti összefoglaló vagy hirdetés email kiegészítő esetén)
- **Ha false:** NEM kap email értesítéseket új állásokról
- **Profil láthatóság:** Mindig látható a munkaadóknak, függetlenül az álláskeresői státusztól
- **Kapcsoló:** Profilbeállítások oldalon ki/be kapcsolható

### 6.4 Kiválasztási Folyamat és Kapcsolati Adatok
1. Munkaadó böngészi a jelentkezőket, de NEM látja a kapcsolati adatokat
2. Munkaadó kiválaszt 1 vagy több jelöltet (positionsAvailable szerint)
3. Kiválasztás után:
   - Munkaadó hozzáfér a kiválasztott(ak) email és telefonszámához
   - Kiválasztottak email értesítést kapnak ("Gratulálunk, kiválasztottak!")
   - NEM kiválasztottak is kapnak értesítést ("Pozíció betöltve, köszönjük")
4. Jelentkezés státusz ACCEPTED-re vált

### 6.5 Hirdetés Fizetési Modell és Kiegészítők
**Láthatóság:**
- **Alap (ingyenes):** Csak aktív madrihok látják
- **Kiterjesztett (fizetős):** Minden madrih látja (képzős, veterán, még nem madrih is)

**Kiegészítők (fizetős, opcionális):**
- **Email értesítő:** Azonnali email az összes álláskeresői státuszú madrihnak
- **Elsőbbségi megjelenés:** Kiemelt pozíció és vizuális kiemelés minden listában
- **Adomány:** Tetszőleges összeg a Somer működésének támogatásához

**Munkaadói szintek:**
1. **Alap:** Minden kiegészítőért fizetni kell
2. **Előfizető (Plus):** Kiterjesztett láthatóság + email értesítő + adomány INGYENES
3. **Partner:** Egyedi árazás (admin állítja)
4. **Kedvezményes:** Egyedi árazás (admin állítja)

**Árazás (admin konfigurálható):**
| Kiegészítő | Alap | Előfizető | Partner | Kedvezményes |
|------------|------|-----------|---------|--------------|
| Kiterjesztett láthatóság | 5000 Ft | INGYENES | Admin | Admin |
| Email értesítő | 2000 Ft | INGYENES | Admin | Admin |
| Elsőbbségi megjelenés | 8000 Ft | 8000 Ft | Admin | Admin |

**Összesített kedvezmény:** Admin állítja (alapértelmezett: 20% ha minden kiegészítőt kiválaszt)

**Kosár és checkout:**
1. Hirdetés űrlap kitöltése
2. Kosár oldal: kiegészítők kiválasztása
3. Ár számítása munkaadói szint szerint
4. Stripe fizetés (ha szükséges)
5. Admin validáció
6. Publikálás + email értesítések

### 6.6 Munkaadói Előfizetés (Plus)
**Előfizetői előnyök:**
- Korlátlan hirdetés kiterjesztett láthatósággal
- Hozzáférés a madrih galériához (böngészés, szűrés, profilok megtekintése)
- Email értesítő és adomány automatikusan ingyenes minden hirdetéshez
- Elsőbbségi megjelenésért továbbra is fizetni kell

**Ár:** Admin konfigurálható (ajánlott: 15 000 - 25 000 HUF/hó)
**Lemondás:** Profil beállításokban bármikor lemondható
**Fizetés:** Stripe recurring payment

### 6.7 Admin Platform Beállítások
**Konfigurálható értékek:**
- Jelentkezési limitek státuszonként (5 státusz)
- Hirdetés kiegészítők árazása (4 munkaadói szint × 3 kiegészítő)
- Összesített kedvezmény % (alapértelmezett: 20%)
- Előfizetési árak (Plus/Partner/Kedvezményes)
- Hirdetés automatikus lejárata (napokban)
- Státusz automatikus lejárata (hónapokban)
- Email értesítések időzítése

### 6.8 Kölcsönös Értékelési Rendszer
- **Munka után +1 nap:** Email értesítés mindkét félnek
- **+4 nap:** Első emlékeztető (ha nem értékelt)
- **+8 nap:** Utolsó emlékeztető
- **Értékelés:** 1-5 csillag + rövid szöveges értékelés
- **Megjelenítés:** 
  - Munkaadó értékelése megjelenik a madrih profilján
  - Madrih értékelése megjelenik a munkaadó profilján
- **Rangsorolás:** Státusz + Értékelés átlaga + Sikeres munkák száma

### 6.9 Hirdetés Validáció
- **Automatikus megjelenítés:** Hirdetések automatikusan aktívvá válnak (MVP)
- **Admin napi összefoglaló:** Email az új hirdetésekről
- **Manuális beavatkozás:** Rendhagyó/nagyobb projektek esetén

### 6.10 Munka Típusok
- **Egyszeri (one-time):** Egyszeri esemény vagy feladat
- **Ismétlődő (recurring):** Rendszeres, visszatérő munka
- **Projekt (project):** Meghatározott időtartamú projekt

### 6.11 Kategóriák (Admin-editable - v1.5)
**Változás:** Minden kategória és dropdown érték admin által szerkeszthető az admin felületen.
- **Externalizált enumok:**
  - Munka kategóriák: Táborvezetés, Rendezvényszervezés, Gyerekfelügyelet, stb.
  - Képzés helye: Somer, MAROM, MAOIH, stb.
  - Skill library: Programtervezés, Csapatépítés, stb.
  - Nyelvek, Régiók, Díjazás típusok, Munka típusok
- **Implementáció:** Configuration content type Strapiban
- **Admin UI:** CRUD műveletek, sorrend változtatás, aktív/inaktív státusz
- **Lokalizáció:** Minden enum érték fordítható minden aktív nyelvre
- **Törlés védelem:** Ha használatban van, csak inaktiválni lehet

### 6.12 Kettős Szerep (Dual Role - v1.5)
**User lehet egyszerre Madrih ÉS Employer:**
- **User model:** Strapi Users & Permissions plugin egyedi szerepkörökkel
  - `role`: Madrih | Employer | Dual | Admin (Strapi role entity referencia)
  - `madrihProfile?: Madrih` - ha null, nincs madrih profil
  - `employerProfile?: Employer` - ha null, nincs employer profil
  - Ha mindkettő profil létezik → role automatikusan 'Dual'
- **Szerepkörök és jogosultságok:**
  - **Madrih role:** Álláskeresés, saját profil, jelentkezések, munkaadók értékelése
  - **Employer role:** Hirdetések kezelése, jelentkezések kezelése, madrichim böngészése és értékelése
  - **Dual role:** Madrih + Employer összes jogosultsága (egyesítve)
  - **Admin role:** Teljes CRUD jogosultság minden content type-ra
- **Profil létrehozás:**
  - **Regisztrációkor:** User választ, hogy Madrih vagy Employer szerepkörrel regisztrál
  - **Második profil aktiválása:** Beállítások → "Madrih/Munkaadói funkciók bekapcsolása" gomb
  - Végigvezetés az onboarding folyamaton (ugyanaz mint regisztrációkor)
  - Második profil létrejön, **User.role automatikusan frissül 'Dual'-ra**
- **Beállítások felület:**
  - **"Felhasználó" fül:** Email, jelszó, nyelv, értesítési preferenciák
  - **"Madrih" fül:** Csak akkor jelenik meg, ha `madrihProfile !== null` (státusz, álláskeresői státusz)
  - **"Munkaadó" fül:** Csak akkor jelenik meg, ha `employerProfile !== null` (előfizetés, munkaadói szint)
- **Nézet váltás (View Switcher):** Header-ben nézetváltás (dropdown vagy toggle)
  - Frontend localStorage tárolja az aktuális nézetet: `currentView = 'madrih' | 'employer'`
  - Route-ok alapján is meghatározható: `/dashboard` = madrih, `/employer/dashboard` = employer
- **Navigation:** Nézettől függően más menü és dashboard
- **Email értesítések:** Külön kezelés mindkét profilhoz
- **Implementáció:** Egy Clerk account, egy Strapi User, egy role (Madrih/Employer/Dual), opcionálisan két profil
- **Jogosultságok (Backend Middleware):**
  ```typescript
  // Admin check
  if (ctx.state.user.role.type !== 'admin') {
    return ctx.forbidden('Admin jogosultság szükséges');
  }
  
  // Madrih funkciók check (Madrih VAGY Dual szerepkör)
  if (ctx.state.user.role.type !== 'madrih' && ctx.state.user.role.type !== 'dual') {
    return ctx.forbidden('Madrih vagy Dual szerepkör szükséges');
  }
  
  // Employer funkciók check (Employer VAGY Dual szerepkör)
  if (ctx.state.user.role.type !== 'employer' && ctx.state.user.role.type !== 'dual') {
    return ctx.forbidden('Employer vagy Dual szerepkör szükséges');
  }
  
  // Dual role check (Settings page)
  const isDualRole = ctx.state.user.role.type === 'dual';
  ```

### 6.13 Hirdetés Életciklus és Újraindítás (v1.5)
**Automatikus lejárat:**
- **Láthatósági idő:** N napig látható (munkaadói tier szerint, alapértelmezett: 30 nap)
  - Alap: 30 nap
  - Előfizető: 30 nap (de korlátlan újraindul kézzel)
  - Partner/Kedvezményes: admin állítja (pl. 60 vagy 90 nap)
- **Számítás:** `expiresAt = publishedAt + daysVisible`
- **Figyelmeztetés:** Email 3 nappal a lejárat előtt: "Hirdetésed hamarosan lejár"

**Újraindítási rendszer:**
- **Maximális újraindítások:** M alkalom (munkaadói tier szerint, alapértelmezett: 3)
- **Újraindításkor:**
  1. `status` = 'active'
  2. `expiresAt` = most + daysVisible nappal
  3. `reactivationCount` növelése
  4. `reactivationHistory` frissítése (timestamp, userId)
- **Opcionális szerkesztés:** Újraindítás előtt lehetőség a hirdetés módosítására
- **Dashboard megjelenés:**
  - Aktív: "Még X nap" badge
  - Lejárt: "Újraindítás" gomb + "Még Y újraindítás lehetséges"
  - Archivált: "Archivált" státusz + "Új hirdetés feladása" CTA

**Végleges archiválás:**
- **Feltétel:** `reactivationCount >= maxReactivations`
- **Eredmény:**
  - `status` = 'archived'
  - `archivedAt` = now
  - Hirdetés nem látható, nem törölhető
  - Új hirdetés feladása szükséges

**Üzleti logika példa:**
```typescript
async function reactivateJobListing(jobId: number, userId: number) {
  const job = await getJobListing(jobId);
  
  // Ellenőrzés: lejárt-e?
  if (job.status !== 'expired') {
    throw new Error('Csak lejárt hirdetést lehet újraindítani');
  }
  
  // Ellenőrzés: van-e még újraindítás?
  if (job.reactivationCount >= job.maxReactivations) {
    throw new Error('Elérted az újraindítások maximális számát. Véglegesen archiválva.');
  }
  
  // Újraindítás
  const now = new Date();
  const newExpiresAt = new Date(now.getTime() + job.daysVisible * 24 * 60 * 60 * 1000);
  
  await updateJobListing(jobId, {
    status: 'active',
    expiresAt: newExpiresAt,
    reactivationCount: job.reactivationCount + 1,
    reactivationHistory: [
      ...(job.reactivationHistory || []),
      {
        reactivatedAt: now,
        reactivatedBy: userId,
        expiresAt: newExpiresAt,
      }
    ],
  });
  
  // Email értesítés (ha kiegészítő aktív)
  if (job.emailNotificationEnabled) {
    await sendJobNotificationToJobSeekers(job);
  }
  
  return { success: true, remainingReactivations: job.maxReactivations - job.reactivationCount - 1 };
}
```

### 6.14 Ideiglenes Veterán Automatikus Váltás (v1.5)
**Üzleti szabály:**
- **Feltétel:** Madrih státusza `veteran-temp` (ideiglenes veterán)
- **Időzítés:** N hónap elteltével (alapértelmezett: 2 hónap), admin konfigurálható
- **Eredmény:** Státusz automatikusan vált `veteran` (végleges veterán) státuszra
- **Email értesítés:** "Státuszod frissült: Most már végleges Veterán vagy!"
- **Számítás:** `statusUpdatedAt` + N hónap < now

**Implementáció (cron job):**
```typescript
async function autoTransitionTempVeterans() {
  const config = await getConfig('tempVeteranTimeoutMonths'); // default: 2
  const cutoffDate = new Date();
  cutoffDate.setMonth(cutoffDate.getMonth() - config);
  
  const tempVeterans = await strapi.db.query('api::madrih.madrih').findMany({
    where: {
      status: 'veteran-temp',
      statusUpdatedAt: { $lt: cutoffDate },
    },
  });
  
  for (const madrih of tempVeterans) {
    await strapi.db.query('api::madrih.madrih').update({
      where: { id: madrih.id },
      data: {
        status: 'veteran',
        statusUpdatedAt: new Date(),
      },
    });
    
    // Email értesítés
    await sendEmail({
      to: madrih.user.email,
      subject: 'Státuszod frissült: Veterán vagy!',
      template: 'temp-veteran-to-veteran',
      data: { firstName: madrih.firstName },
    });
  }
}
```

### 6.15 Teljes Nemzetköziesítés (Full i18n - v1.5)
**Platform korlátlan számú nyelvet támogat:**
- **MVP nyelvek:** Magyar (hu) és Angol (en)
- **Bővíthetőség:** Admin bármikor hozzáadhat új nyelveket
- **Frontend:** react-i18next, JSON nyelvi fájlok (`/src/i18n/locales/{lang}.json`)
- **Backend:** Strapi i18n plugin, minden content type lokalizálható
- **Fallback:** Ha fordítás hiányzik → angol (en)
- **Admin nyelvi kezelés:**
  - Új nyelv hozzáadása: kód (pl. "de"), név (pl. "Deutsch")
  - Nyelvi fájlok feltöltése/szerkesztése
  - Aktív/Inaktív státusz (csak aktív nyelvek jelennek meg)
- **Best practices:**
  - Kulcs alapú fordítás: `"profile.title": "Profil"`
  - Dátum/idő/szám formázás locale szerint (Intl API)
  - Pluralizáció támogatása (i18next)
  - RTL nyelvek támogatása (jövőbeli fázis)

---

## 7. Key Features to Implement (MVP)

### Phase 1: Core Infrastructure
1. **Authentication Setup (Clerk)**
   - Integrate Clerk in frontend
   - User registration with role selection (madrih/employer)
   - OAuth providers: Google és Facebook
   - Email/password authentication
   - JWT validation middleware in Strapi
   - Role-based access control

2. **Database Setup (Strapi)**
   - Create all content types (User, Madrih, Employer, JobListing, Application, Rating, Skill)
   - Define relationships
   - Seed data for Skills
   - Configure Cloudinary for file uploads

3. **Basic Frontend Scaffold**
   - Setup Vite + React + TypeScript
   - Install and configure dependencies
   - Create basic routing structure
   - Setup Tailwind + shadcn/ui
   - Create layout components (Header, Footer, Sidebar)

### Phase 2: Madrih Features
1. **Madrih Registration & Onboarding**
   - Multi-step wizard (5 steps)
   - Profile picture upload
   - Training details form
   - Active years component (dynamic list)
   - Skills selection (multi-select)
   - Languages input
   - Progress bar indicator
   - Form validation with Zod

2. **Madrih Profile Management**
   - View own profile
   - Edit profile
   - Profile completeness indicator
   - Validation status display

3. **Job Browsing**
   - Public job listings page
   - Advanced filters (category, date, compensation, skills, location)
   - Search functionality
   - Job detail page
   - Responsive card layout

4. **Application Flow**
   - "Apply" button on job detail
   - Application modal with cover letter
   - Application submission
   - "My Applications" dashboard
   - Application status tracking

5. **Madrih Dashboard**
   - Statistics cards (applications count, views, rating)
   - Profile status alert (pending validation)
   - Recommended jobs
   - Recent activity

### Phase 3: Employer Features
1. **Employer Registration**
   - Company/individual profile setup
   - Contact information

2. **Job Posting**
   - Multi-step job creation form (4 steps)
   - Rich text editor for description
   - Date pickers for timing
   - Compensation configuration
   - Skills and requirements selection
   - Visibility toggle (active-only vs. all madrichim)
   - Preview before submission

3. **Employer Dashboard**
   - "My Job Listings" with tabs (active, pending, closed)
   - Application count indicators
   - Quick actions (edit, view applicants)

4. **Applicant Management**
   - View all applicants for a job
   - Applicant profile preview
   - Accept/reject applicants
   - Communication (email integration)
   - Status updates

5. **Rating System**
   - Post-job rating form
   - 1-5 star rating
   - Optional text review
   - Category ratings (professionalism, communication, etc.)
   - Rating display on madrih profile

### Phase 4: Admin Features
1. **Admin Dashboard**
   - Statistics overview (users, jobs, applications, ratings)
   - Pending validations counter
   - Recent activity feed
   - Quick action buttons

2. **Profile Validation**
   - List of pending madrih profiles
   - Profile detail view with completeness checks
   - Approve/reject actions
   - Rejection reason input
   - Email notifications

3. **Job Validation**
   - List of pending job listings
   - Job detail review
   - Approve/reject actions
   - Rejection reason
   - Email notifications

4. **User Management**
   - User list with filters
   - Role management
   - Manual status updates for madrichim
   - Account suspension

5. **Analytics & Reports**
   - Registration trends (charts)
   - Job categories breakdown
   - Application success rate
   - Average ratings
   - Platform health metrics

### Phase 5: Cross-cutting Features
1. **Notifications**
   - Email notifications for:
     - Profile validation results
     - Job validation results
     - New applications (employer)
     - Application status updates (madrih)
     - Rating requests

2. **Background Jobs (Cron)**
   - Auto-expire old job listings
   - Check madrih status expiry
   - Send rating reminders

3. **Error Handling & Loading States**
   - Consistent error responses
   - Toast notifications
   - Skeleton loaders
   - Empty states

4. **Responsive Design**
   - Mobile-first approach
   - Tablet optimization
   - Desktop enhancements

---

## 7. Development Guidelines

### Code Style & Best Practices

#### Frontend (React/TypeScript)
- **Component structure:** Functional components with hooks
- **Type safety:** Use TypeScript for all components, strongly typed props
- **State management:** 
  - Use TanStack Query for server state (caching, refetching)
  - Use Zustand for global UI state
  - Avoid prop drilling
- **Hooks:** Create custom hooks for reusable logic
- **Error boundaries:** Wrap main sections
- **Lazy loading:** Code-split routes with `React.lazy()`
- **Form handling:** React Hook Form + Zod schemas
- **API calls:** Centralize in service files (e.g., `features/jobs/services/jobService.ts`)

**Example component structure:**
```typescript
// features/jobs/components/JobCard.tsx
import { Badge } from '@/components/ui/badge';
import { Button } from '@/components/ui/button';
import type { JobListing } from '@/types/job';

interface JobCardProps {
  job: JobListing;
  onApply?: (jobId: number) => void;
}

export const JobCard: React.FC<JobCardProps> = ({ job, onApply }) => {
  return (
    <div className="border rounded-lg p-4">
      <Badge>{job.category}</Badge>
      <h3 className="text-xl font-semibold">{job.title}</h3>
      <p className="text-gray-600">{job.description.slice(0, 100)}...</p>
      {onApply && (
        <Button onClick={() => onApply(job.id)}>Jelentkezem</Button>
      )}
    </div>
  );
};
```

**Example service:**
```typescript
// features/jobs/services/jobService.ts
import apiClient from '@/lib/apiClient';
import type { JobListing, JobFilters } from '@/types/job';

export const jobService = {
  async getJobs(filters?: JobFilters): Promise<JobListing[]> {
    const { data } = await apiClient.get('/api/job-listings/public', {
      params: filters,
    });
    return data.data;
  },

  async getJobById(id: number): Promise<JobListing> {
    const { data } = await apiClient.get(`/api/job-listings/public/${id}`);
    return data.data;
  },

  async createJob(jobData: CreateJobDTO): Promise<JobListing> {
    const { data } = await apiClient.post('/api/job-listings', jobData);
    return data.data;
  },
};
```

**Example hook:**
```typescript
// features/jobs/hooks/useJobs.ts
import { useQuery } from '@tanstack/react-query';
import { jobService } from '../services/jobService';
import type { JobFilters } from '@/types/job';

export const useJobs = (filters?: JobFilters) => {
  return useQuery({
    queryKey: ['jobs', filters],
    queryFn: () => jobService.getJobs(filters),
    staleTime: 5 * 60 * 1000, // 5 minutes
  });
};
```

#### Backend (Strapi/TypeScript)
- **Content types:** Define schemas in JSON, use lifecycle hooks for business logic
- **Controllers:** Keep thin, delegate to services
- **Services:** Implement business logic, reusable functions
- **Middlewares:** Custom auth, role checks
- **Validation:** Use Strapi's built-in validation + custom validators
- **Error handling:** Use consistent error response format

**Example controller:**
```typescript
// src/api/madrih/controllers/madrih.ts
import { factories } from '@strapi/strapi';

export default factories.createCoreController(
  'api::madrih.madrih',
  ({ strapi }) => ({
    async validate(ctx) {
      const { id } = ctx.params;
      const user = ctx.state.user;

      if (user.role !== 'admin') {
        return ctx.forbidden('Only admins can validate profiles');
      }

      const madrih = await strapi.service('api::madrih.madrih').validate(
        id,
        user.id
      );

      return { data: madrih };
    },
  })
);
```

**Example service:**
```typescript
// src/api/madrih/services/madrih.ts
import { factories } from '@strapi/strapi';

export default factories.createCoreService(
  'api::madrih.madrih',
  ({ strapi }) => ({
    async validate(madrihId: number, validatedBy: number) {
      const madrih = await strapi.entityService.update(
        'api::madrih.madrih',
        madrihId,
        {
          data: {
            isValidated: true,
            validatedBy,
            validatedAt: new Date(),
          },
        }
      );

      // Send notification email
      await strapi.plugins['email'].services.email.send({
        to: madrih.user.email,
        subject: 'Profilod jóváhagyásra került',
        template: 'profile-validated',
        data: { madrihName: madrih.firstName },
      });

      return madrih;
    },
  })
);
```

**Example lifecycle hook:**
```typescript
// src/api/madrih/content-types/madrih/lifecycles.ts
export default {
  async beforeUpdate(event) {
    const { data } = event.params;
    
    // Auto-calculate profile completeness
    const requiredFields = [
      'firstName',
      'lastName',
      'trainingYear',
      'trainingPlace',
      'profilePicture',
    ];
    
    const isComplete = requiredFields.every(field => data[field]);
    
    if (isComplete !== undefined) {
      event.params.data.isProfileComplete = isComplete;
    }
  },
};
```

### Naming Conventions
- **Files:** kebab-case (e.g., `job-card.tsx`, `job-service.ts`)
- **Components:** PascalCase (e.g., `JobCard`, `MadrihDashboard`)
- **Functions/variables:** camelCase (e.g., `getUserProfile`, `isLoading`)
- **Constants:** UPPER_SNAKE_CASE (e.g., `API_BASE_URL`)
- **Types/Interfaces:** PascalCase (e.g., `JobListing`, `MadrihProfile`)

### Git Workflow
- **Branches:** 
  - `main` - production-ready code
  - `develop` - integration branch
  - `feature/feature-name` - feature branches
  - `bugfix/bug-description` - bug fixes
- **Commits:** Use conventional commits (e.g., `feat: add job listing page`, `fix: resolve auth bug`)
- **Pull requests:** Require review before merging to `main`

### Testing (Post-MVP priority)
- **Frontend:** Vitest + React Testing Library
- **Backend:** Jest for services and controllers
- **E2E:** Playwright for critical flows

---

## 8. Implementation Priorities

### Critical Path (Must-have for MVP)
1. ✅ Clerk authentication setup
2. ✅ Strapi content types and relationships
3. ✅ Madrih onboarding flow
4. ✅ Job listing creation and browsing
5. ✅ Application submission and tracking
6. ✅ Admin validation workflows
7. ✅ Email notifications

### High Priority (Should-have for MVP)
1. Madrih gallery (public profiles)
2. Employer dashboard
3. Rating system
4. Advanced filtering and search
5. Responsive design optimization

### Medium Priority (Nice-to-have for MVP)
1. Analytics dashboard for admins
2. Background jobs (cron)
3. Profile completion wizard improvements
4. Automated matching suggestions

### Low Priority (Post-MVP)
1. In-app chat
2. Mobile app
3. Payment integration (for job postings)
4. Mutual ratings (madrichim rate employers)

---

## 9. Prompting Instructions for AI Agent

When implementing features, follow this structure:

### For Frontend Features:
1. **Read documentation:** Start by reading relevant sections from `docs/` (especially `PRD.md`, `TECHNICAL_ARCHITECTURE.md`, `USER_FLOWS_WIREFRAMES.md`)
2. **Create types first:** Define TypeScript types based on data model
3. **Create services:** API client functions for backend communication
4. **Create hooks:** TanStack Query hooks for data fetching/mutations
5. **Create components:** UI components with proper props and types
6. **Create pages:** Assemble components into pages
7. **Add routes:** Configure routes in React Router
8. **Test manually:** Ensure functionality works end-to-end

### For Backend Features:
1. **Read documentation:** Refer to `DATA_MODEL_API.md` for schemas and endpoints
2. **Create content type schema:** Define `schema.json` for new entities
3. **Create relationships:** Configure relations between content types
4. **Create custom controllers:** Extend default CRUD if needed
5. **Create services:** Implement business logic
6. **Create middlewares:** Add authentication/authorization logic
7. **Create lifecycle hooks:** Add data validation, auto-calculations
8. **Test with Postman/Thunder Client:** Verify API responses

### Example Prompt for AI Agent:
```
Implement the "Job Application" feature on the frontend:
1. Read the application flow from docs/USER_FLOWS_WIREFRAMES.md section 5.3
2. Create TypeScript types for Application based on docs/DATA_MODEL_API.md
3. Create applicationService with createApplication API call
4. Create useCreateApplication hook with useMutation
5. Create ApplicationDialog component with form (cover letter, file upload)
6. Integrate ApplicationDialog into JobDetail page
7. Add success toast notification
8. Handle error states
9. Update "My Applications" page to show new application

Use React Hook Form + Zod for form validation.
Use shadcn/ui Dialog, Textarea, Button components.
Follow the existing code structure in features/jobs/.
```

---

## 10. Important Reminders

### Security
- ✅ Always validate user input (frontend AND backend)
- ✅ Use Clerk JWT for authentication, verify in Strapi middleware
- ✅ Implement RBAC: check user role before sensitive operations
- ✅ Sanitize user-generated content (prevent XSS)
- ✅ Use HTTPS in production
- ✅ Never expose sensitive data in API responses (e.g., other users' emails)

### Performance
- ✅ Optimize images (Cloudinary auto-optimization)
- ✅ Use pagination for lists (default 25 items)
- ✅ Implement caching with TanStack Query
- ✅ Lazy load routes and heavy components
- ✅ Use database indexes for frequently queried fields

### UX/UI
- ✅ Always show loading states (skeletons, spinners)
- ✅ Provide clear error messages
- ✅ Use empty states when no data
- ✅ Mobile-first responsive design
- ✅ Accessible components (WCAG AA)
- ✅ Consistent design system (shadcn/ui)

### Data Integrity
- ✅ Validate data on both client and server
- ✅ Use transactions for critical operations
- ✅ Implement soft deletes where appropriate
- ✅ Log important actions (audit trail)
- ✅ Send email notifications for state changes

### Hungarian Language
- ✅ All user-facing text in Hungarian
- ✅ Use Hungarian date/time formats
- ✅ Currency in HUF (Hungarian Forint)
- ✅ Consider Hungarian keyboard layouts in forms

---

## 11. Resources & References

### Documentation Files
- `docs/PRD.md` - Product Requirements Document
- `docs/TECHNICAL_ARCHITECTURE.md` - System architecture and tech stack
- `docs/DATA_MODEL_API.md` - Detailed data models and API specs
- `docs/USER_FLOWS_WIREFRAMES.md` - User journeys and wireframes

### External Resources
- **Clerk Docs:** https://clerk.com/docs
- **Strapi Docs:** https://docs.strapi.io/
- **React Query Docs:** https://tanstack.com/query/latest/docs/react/overview
- **shadcn/ui Docs:** https://ui.shadcn.com/
- **Tailwind CSS Docs:** https://tailwindcss.com/docs

### Design System
- **Colors:** Use Tailwind color palette with custom primary (Somer blue)
- **Typography:** Inter or Poppins font family
- **Spacing:** 4px base grid (8px, 16px, 24px, etc.)
- **Components:** shadcn/ui (Radix UI primitives)

---

## 12. Getting Started Checklist

When starting implementation, ensure:

- [ ] Read all documentation files in `docs/`
- [ ] Understand the data model and relationships
- [ ] Review user flows and wireframes
- [ ] Set up development environment:
  - [ ] Node.js 18+ installed
  - [ ] PostgreSQL running (Docker or local)
  - [ ] Clerk account created
  - [ ] Cloudinary account created
  - [ ] Email service (Resend/SendGrid) configured
- [ ] Clone and setup repositories:
  - [ ] Frontend: `cd frontend && npm install`
  - [ ] Backend: `cd backend && npm install`
- [ ] Configure environment variables (`.env` files)
- [ ] Run database migrations (Strapi auto-generates)
- [ ] Seed initial data (Skills)
- [ ] Start dev servers:
  - [ ] Frontend: `npm run dev` (port 5173)
  - [ ] Backend: `npm run develop` (port 1337)
- [ ] Verify Clerk authentication works
- [ ] Test API endpoints with Postman/Thunder Client

---

## 13. Success Criteria

The MVP is considered successful when:

✅ **Madrih can:**
- Register and complete onboarding
- Browse and search job listings
- Apply to jobs with cover letter
- View application status
- Edit profile
- Receive email notifications

✅ **Employer can:**
- Register
- Post job listings (pending validation)
- View and filter applicants
- Accept/reject applicants
- Rate madrichim after job completion
- Receive email notifications

✅ **Admin can:**
- View dashboard with statistics
- Validate madrih profiles
- Validate job listings
- Manage users (roles, status)
- View analytics and reports

✅ **System:**
- Responsive design works on mobile, tablet, desktop
- All forms have proper validation
- Error handling is consistent
- Loading states are visible
- Email notifications are sent
- No critical security vulnerabilities

---

## 14. Next Steps After MVP

Post-MVP features to consider:
1. **In-app messaging:** Replace email with chat
2. **Advanced search:** Elasticsearch integration
3. **AI matching:** Recommend jobs to madrichim based on skills
4. **Payment integration:** Stripe for job posting fees
5. **Mobile app:** React Native or Flutter
6. **Analytics dashboard:** Detailed insights for admins
7. **Public API:** Allow third-party integrations
8. **Calendar integration:** Sync job dates with Google Calendar
9. **Team applications:** Multiple madrichim apply together
10. **Employer ratings:** Madrichim rate employers (mutual feedback)

---

**End of AI Agent Prompt**

**Remember:** This is a mission-driven platform to strengthen the Jewish community and reward volunteering. Focus on user experience, reliability, and community values in every decision. Good luck! 🚀
