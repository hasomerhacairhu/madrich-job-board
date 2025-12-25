# Data Model & API Specification
## Madrih Job Board Platform

**Verzió:** 1.5  
**Dátum:** 2025-12-25

---

## 1. Adatmodell részletes specifikáció

### 1.1 User (Alap - Clerk + Strapi)

**Clerk által kezelt mezők:**
- `id` (Clerk user ID)
- `email`
- `emailVerified`
- `firstName` / `lastName` (opcionális)
- `profileImageUrl`

**Strapi-ban tárolt kiegészítő adatok:**
```typescript
interface User {
  id: number;
  clerkId: string;              // Clerk user ID (unique)
  email: string;                 // Email Clerk-ből szinkronizálva
  role: StrapiRole;              // Strapi Users & Permissions plugin role (Madrih, Employer, Admin)
  madrihProfile?: Madrih;        // One-to-one relation (optional)
  employerProfile?: Employer;    // One-to-one relation (optional)
  createdAt: Date;
  updatedAt: Date;
}

// Strapi Users & Permissions plugin szerepkörök:
// 1. Public (default, nem bejelentkezett)
// 2. Madrih (csak madrih funkciók - álláskeresés, saját profil, jelentkezések)
// 3. Employer (csak employer funkciók - hirdetések, jelentkezések kezelése)
// 4. Dual (egyesített szerepkör - Madrih + Employer összes jogosultsága)
// 5. Admin (adminisztrátori teljes jogosultság)

// Szerepkör logika:
// - Ha csak madrihProfile létezik → User.role = 'Madrih'
// - Ha csak employerProfile létezik → User.role = 'Employer'
// - Ha mindkettő profil létezik → User.role = 'Dual' (automatikusan frissítjük)
// - Frontend localStorage tárolja az aktuális nézetet: currentView = 'madrih' | 'employer'
// - Jogosultságok: a role határozza meg az engedélyeket
```

**Validációs szabályok:**
- `clerkId`: kötelező, unique, string
- `email`: kötelező, unique, email formátum
- `role`: kötelező, Strapi role referencia

**Seed Data - Strapi szerepkörök (bootstrap):**
```typescript
// database/seeders/roles.ts
const roles = [
  {
    name: 'Madrih',
    description: 'Madrich felhasználói szerepkör - álláskeresés, profilkezelés, jelentkezések',
    type: 'madrih',
    permissions: {
      // Saját profil kezelése
      'api::madrih.madrih': ['find', 'findOne', 'update'], // csak saját profil
      // Állások böngészése
      'api::job-listing.job-listing': ['find', 'findOne'],
      // Jelentkezések
      'api::application.application': ['create', 'find', 'findOne', 'update', 'delete'], // csak saját
      // Értékelések
      'api::rating.rating': ['find', 'findOne', 'create'], // munkaadók értékelése
      // Skill-ek
      'api::skill.skill': ['find', 'findOne'],
      // Konfiguráció (read-only)
      'api::configuration.configuration': ['find', 'findOne']
    }
  },
  {
    name: 'Employer',
    description: 'Munkaadói szerepkör - hirdetések kezelése, jelentkezések kezelése',
    type: 'employer',
    permissions: {
      // Saját employer profil
      'api::employer.employer': ['find', 'findOne', 'update'], // csak saját
      // Hirdetések
      'api::job-listing.job-listing': ['create', 'find', 'findOne', 'update', 'delete'], // csak saját
      // Jelentkezések (csak saját hirdetésekhez)
      'api::application.application': ['find', 'findOne', 'update'], // read + status change
      // Értékelések
      'api::rating.rating': ['find', 'findOne', 'create'], // madrichim értékelése
      // Madrichim böngészése
      'api::madrih.madrih': ['find', 'findOne'], // csak publikus mezők
      // Skill-ek
      'api::skill.skill': ['find', 'findOne'],
      // Konfiguráció (read-only)
      'api::configuration.configuration': ['find', 'findOne']
    }
  },
  {
    name: 'Admin',
    description: 'Adminisztrátor - teljes jogosultság',
    type: 'admin',
    permissions: {
      // Minden content type-ra teljes CRUD
      '*': ['create', 'find', 'findOne', 'update', 'delete']
    }
  }
];
```

**Szerepkör váltás (Automatikus frissítés Dual szerepkörre):**
- **Első regisztráció:** User választja a kezdeti szerepkört (Madrih vagy Employer)
- **Második profil aktiválása:** 
  1. Beállítások → "Madrih/Munkaadói funkciók bekapcsolása" gomb
  2. Második profil létrehozása (onboarding flow)
  3. **User.role automatikusan frissül 'Dual'-ra** (lifecycle hook vagy controller logika)
  4. Jogosultságok: Dual szerepkör = Madrih + Employer összes engedélye
- **Profil törlés:** Ha az egyik profilt törlik, User.role visszaáll Madrih vagy Employer-re
- **Frontend nézetváltás:** localStorage `currentView` alapján UI + routing
- **Backend middleware:** Ellenőrzi a role-t és profil létezést:
  ```typescript
  // Madrih-specifikus endpoint
  if (ctx.state.user.role.type !== 'madrih' && ctx.state.user.role.type !== 'dual') {
    return ctx.forbidden('Madrih vagy Dual szerepkör szükséges');
  }
  // Employer-specifikus endpoint
  if (ctx.state.user.role.type !== 'employer' && ctx.state.user.role.type !== 'dual') {
    return ctx.forbidden('Employer vagy Dual szerepkör szükséges');
  }
  ```

---

### 1.2 Madrih Profile

```typescript
interface Madrih {
  id: number;
  user: User;                    // One-to-one relation
  
  // Alapadatok
  firstName: string;              // Kötelező, min 2, max 50 karakter
  lastName: string;               // Kötelező, min 2, max 50 karakter
  phoneNumber?: string;           // Opcionális, +36 formátum
  profilePicture?: Media;         // One-to-one media relation
  bio?: string;                   // Max 500 karakter
  
  // Madrih státusz
  status: MadrihStatus;
  trainingYear?: number;          // Year (pl. 2020), kötelező ha képzős vagy aktív
  trainingPlace?: TrainingPlace;  // Kötelező ha képzős vagy aktív
  activeYears: ActiveYear[];      // One-to-many component
  lastStatusUpdate?: Date;        // Utolsó státusz változás
  statusExpiresAt?: Date;         // Aktív státusz lejárati ideje
  
  // Képességek
  strengths: Skill[];             // Many-to-many relation
  civilSkills?: string[];         // JSON array of strings
  languages: Language[];          // One-to-many component
  
  // Álláskeresés
  isJobSeeking: boolean;          // Éppen állást keres-e (alapértelmezett: true)
  
  // Validáció
  isProfileComplete: boolean;     // Auto-calculated
  isValidated: boolean;           // Admin által jóváhagyott
  validatedBy?: User;             // Admin user aki validálta
  validatedAt?: Date;
  validationNotes?: string;       // Admin megjegyzések
  
  // Kapcsolatok
  applications: Application[];    // One-to-many
  ratings: Rating[];              // One-to-many
  averageRating: number;          // Auto-calculated, default 0
  
  // Timestamps
  createdAt: Date;
  updatedAt: Date;
}

// Enums
enum MadrihStatus {
  NOT_MADRIH = 'not-madrih',
  TRAINEE = 'trainee',
  ACTIVE = 'active',
  VETERAN_TEMP = 'veteran-temp',
  VETERAN = 'veteran'
}

enum TrainingPlace {
  SZARVAS = 'szarvas',
  SOMER = 'somer',
  HANOAR = 'hanoar',
  SAHAR = 'sahar',
  OTHER = 'other'
}

// Components
interface ActiveYear {
  organization: string;           // Kötelező, pl. "Szarvas", "Somer Budapest"
  startDate: Date;                // Kötelező
  endDate?: Date;                 // Opcionális, ha null akkor jelenleg aktív
  isCurrent: boolean;             // true ha jelenleg is aktív
  role?: string;                  // Opcionális, pl. "Madrich", "Táborvezető"
}

interface Language {
  language: string;               // Kötelező, pl. "Magyar", "English"
  level: LanguageLevel;           // Kötelező
}

enum LanguageLevel {
  A1 = 'A1',
  A2 = 'A2',
  B1 = 'B1',
  B2 = 'B2',
  C1 = 'C1',
  C2 = 'C2'
}
```

**Üzleti logika:**

**Profil teljességének számítása:**
```typescript
function calculateProfileCompleteness(madrih: Madrih): boolean {
  const requiredFields = [
    madrih.firstName,
    madrih.lastName,
    madrih.profilePicture,
    madrih.trainingYear,
    madrih.trainingPlace,
    madrih.strengths.length > 0,
    madrih.languages.length > 0,
  ];
  
  return requiredFields.every(field => !!field);
}
```

**Státusz automatikus frissítése:**
```typescript
function calculateMadrihStatus(madrih: Madrih): MadrihStatus {
  const now = new Date();
  const currentActiveYears = madrih.activeYears.filter(
    year => year.isCurrent || (year.endDate && year.endDate > now)
  );
  
  if (currentActiveYears.length > 0) {
    return MadrihStatus.ACTIVE;
  }
  
  if (madrih.trainingYear && !madrih.activeYears.length) {
    return MadrihStatus.TRAINEE;
  }
  
  if (madrih.activeYears.length > 0) {
    return MadrihStatus.VETERAN;
  }
  
  return MadrihStatus.NOT_MADRIH;
}
```

---

### 1.3 Skill (Referencia adat)

```typescript
interface Skill {
  id: number;
  name: string;                   // Kötelező, unique, pl. "Csoportvezetés"
  nameEn?: string;                // Angol fordítás
  category: SkillCategory;        // Kategorizálás
  description?: string;           // Rövid leírás
  icon?: string;                  // Ikon név (pl. Lucide icon name)
  
  // Kapcsolatok
  madrichim: Madrih[];            // Many-to-many
  jobListings: JobListing[];      // Many-to-many
  
  // Statisztika
  usageCount?: number;            // Hány madrih használja
  
  createdAt: Date;
  updatedAt: Date;
}

enum SkillCategory {
  LEADERSHIP = 'leadership',      // Vezetés
  PROGRAMMING = 'programming',    // Programszervezés
  SPORTS = 'sports',              // Sport
  ARTS = 'arts',                  // Művészetek
  MUSIC = 'music',                // Zene
  CRAFTS = 'crafts',              // Kézművesség
  EDUCATION = 'education',        // Oktatás
  TECHNICAL = 'technical',        // Technikai
  LANGUAGE = 'language',          // Nyelvtudás
  OTHER = 'other'                 // Egyéb
}
```

**Előre definiált skill-ek (seed data):**
```typescript
const defaultSkills: Partial<Skill>[] = [
  // Vezetés
  { name: 'Csoportvezetés', nameEn: 'Group Leadership', category: 'leadership' },
  { name: 'Konfliktuskezelés', nameEn: 'Conflict Resolution', category: 'leadership' },
  { name: 'Mentorálás', nameEn: 'Mentoring', category: 'leadership' },
  
  // Programszervezés
  { name: 'Rendezvényszervezés', nameEn: 'Event Organization', category: 'programming' },
  { name: 'Játékvezetés', nameEn: 'Game Facilitation', category: 'programming' },
  { name: 'Táborvezetés', nameEn: 'Camp Leadership', category: 'programming' },
  { name: 'Workshop vezetés', nameEn: 'Workshop Facilitation', category: 'programming' },
  
  // Sport
  { name: 'Foci', nameEn: 'Football', category: 'sports' },
  { name: 'Kosárlabda', nameEn: 'Basketball', category: 'sports' },
  { name: 'Úszás', nameEn: 'Swimming', category: 'sports' },
  
  // Művészetek
  { name: 'Rajzolás', nameEn: 'Drawing', category: 'arts' },
  { name: 'Kézművesség', nameEn: 'Crafts', category: 'crafts' },
  { name: 'Színjátszás', nameEn: 'Drama', category: 'arts' },
  
  // Zene
  { name: 'Énekvezénylés', nameEn: 'Singing', category: 'music' },
  { name: 'Gitár', nameEn: 'Guitar', category: 'music' },
  { name: 'Zongora', nameEn: 'Piano', category: 'music' },
  
  // Oktatás
  { name: 'Korrepetálás', nameEn: 'Tutoring', category: 'education' },
  { name: 'Nyelvoktatás', nameEn: 'Language Teaching', category: 'education' },
  
  // Technikai
  { name: 'Fotózás', nameEn: 'Photography', category: 'technical' },
  { name: 'Videózás', nameEn: 'Videography', category: 'technical' },
  { name: 'Közösségi média kezelés', nameEn: 'Social Media', category: 'technical' },
  
  // Egyéb
  { name: 'Főzés', nameEn: 'Cooking', category: 'other' },
  { name: 'Bébiszitter', nameEn: 'Babysitting', category: 'other' },
];
```

---

### 1.4 Employer

```typescript
interface Employer {
  id: number;
  user: User;                     // One-to-one relation
  
  // Alapadatok
  type: EmployerType;
  contactPerson: string;          // Kötelező
  phoneNumber?: string;
  
  // Szervezeti adatok
  companyName?: string;           // Kötelező ha type !== 'individual'
  description?: string;           // Max 1000 karakter
  website?: string;               // URL formátum
  logo?: Media;                   // One-to-one media relation
  
  // Cím (opcionális)
  address?: Address;              // JSON component
  
  // Munkaadói szint és előfizetés
  tier: EmployerTier;             // Alapértelmezett: BASIC
  subscriptionStatus?: SubscriptionStatus; // Csak SUBSCRIBER tier esetén
  subscriptionStartedAt?: Date;
  subscriptionEndsAt?: Date;
  subscriptionCancelledAt?: Date;
  
  // Kapcsolatok
  jobListings: JobListing[];      // One-to-many
  ratingsReceived: Rating[];      // One-to-many (madrihok értékelései)
  
  // Statisztika
  totalJobsPosted: number;        // Auto-calculated
  activeJobsCount: number;        // Auto-calculated
  averageRating: number;          // Auto-calculated, default 0 (madrihok értékelései alapján)
  
  // Verifikáció
  isVerified: boolean;            // Admin által hitelesített
  verifiedAt?: Date;
  
  createdAt: Date;
  updatedAt: Date;
}

enum EmployerType {
  INDIVIDUAL = 'individual',      // Magánszemély
  ORGANIZATION = 'organization',  // Non-profit szervezet
  BUSINESS = 'business'           // Vállalkozás
}

enum EmployerTier {
  BASIC = 'basic',                // Ingyenes (alapértelmezett)
  SUBSCRIBER = 'subscriber',      // Előfizető (Plus) - havi díj
  PARTNER = 'partner',            // Partner - egyedi megállapodás
  DISCOUNTED = 'discounted'       // Kedvezményes - egyedi megállapodás
}

enum SubscriptionStatus {
  ACTIVE = 'active',              // Aktív előfizetés
  CANCELLED = 'cancelled',        // Lemondott (fut a ciklus végéig)
  EXPIRED = 'expired'             // Lejárt
}

// JSON component
interface Address {
  country?: string;
  city?: string;
  postalCode?: string;
  street?: string;
}
```

---

### 1.5 Job Listing

```typescript
interface JobListing {
  id: number;
  employer: Employer;             // Many-to-one relation
  
  // Alapadatok
  title: string;                  // Kötelező, max 100 karakter
  description: string;            // Kötelező, richtext, max 5000 karakter
  category: JobCategory;          // TODO: Kategóriák véglegesítése
  positionsAvailable: number;     // Hány embert keresnek (default: 1)
  
  // Időzítés
  jobType: JobType;               // Alkalmi vagy állandó
  startDate?: Date;               // Opcionális (ha nincs megadva, ASAP)
  endDate?: Date;                 // Opcionális
  duration?: string;              // pl. "2 óra", "3 nap"
  isFlexible: boolean;            // Rugalmas időbeosztás?
  
  // Lokáció
  location?: string;              // pl. "Budapest, 13. kerület"
  isRemote: boolean;              // Távmunka lehetősége
  
  // Díjazás
  compensationType: CompensationType;
  compensationAmount: number;     // Forintban
  currency: string;               // Default 'HUF'
  paymentMethod?: string;         // pl. "készpénz", "utalás"
  
  // Követelmények
  requiredSkills: Skill[];        // Many-to-many
  requiredLanguages?: string[];   // JSON array
  minimumExperience?: string;     // Szabadszöveges
  otherRequirements?: string;     // Richtext
  
  // Láthatóság
  visibility: JobVisibility;      // Kinek látható
  
  // Kapcsolattartás
  contactName: string;            // Kötelező
  contactEmail: string;           // Kötelező, email formátum
  contactPhone?: string;
  preferredContactMethod?: 'email' | 'phone' | 'both';
  
  // Státusz és validáció
  status: JobListingStatus;
  isValidated: boolean;
  validatedBy?: User;             // Admin
  validatedAt?: Date;
  validationNotes?: string;
  rejectionReason?: string;
  
  // Kapcsolatok
  applications: Application[];    // One-to-many
  selectedApplicant?: Application; // Kiválasztott jelentkező
  
  // Lejárat és újraindítás (v1.5)
  daysVisible: number;            // Hány napig látható (tier alapján, alapértelmezett: 30)
  expiresAt?: Date;               // Automatikus lejárat dátuma (publishedAt + daysVisible)
  archivedAt?: Date;              // Véglegesen archiválva (nullable)
  reactivationCount: number;      // Hányszor volt újraindítva (alapértelmezett: 0)
  maxReactivations: number;       // Maximum hány újraindítás (tier alapján, alapértelmezett: 3)
  reactivationHistory?: ReactivationRecord[]; // JSON array
  
  // Statisztika
  viewCount: number;              // Megtekintések száma
  applicationCount: number;       // Jelentkezések száma
  
  createdAt: Date;
  updatedAt: Date;
  publishedAt?: Date;             // Amikor aktívvá vált
}

// Reactivation record
interface ReactivationRecord {
  reactivatedAt: Date;            // Mikor indították újra
  reactivatedBy: number;          // User ID
  expiresAt: Date;                // Új lejárati dátum
}

enum JobCategory {
  // TODO: Kategóriák véglegesítése a stakeholderekkel
  // Jelenlegi javaslatok:
  CAMP_LEADERSHIP = 'camp-leadership',      // Táborvezetés
  EVENT_ORGANIZATION = 'event-organization', // Rendezvényszervezés
  CHILDCARE = 'childcare',                   // Gyerekfelügyelet/Bébiszitter
  TUTORING = 'tutoring',                     // Korrepetálás/Oktatás
  TRANSLATION = 'translation',               // Fordítás
  ADMINISTRATION = 'administration',         // Adminisztráció
  PROGRAM_LEADING = 'program-leading',       // Programvezetés
  SPORTS = 'sports',                         // Sport tevékenységek
  ARTS = 'arts',                             // Művészeti programok
  OTHER = 'other'                            // Egyéb
}

enum JobType {
  OCCASIONAL = 'occasional',      // Alkalmi munka (egyszeri vagy rövid távú)
  PERMANENT = 'permanent'         // Állandó foglalkoztatás (ismétlődő vagy hosszú távú)
}

enum CompensationType {
  HOURLY = 'hourly',              // Óradíj
  FIXED = 'fixed',                // Fix összeg
  DAILY = 'daily'                 // Napi díj
}

enum JobVisibility {
  ACTIVE_ONLY = 'active-only',    // Csak aktív madrihoknak (ingyenes)
  ALL_MADRICHIM = 'all-madrichim' // Minden madrihnak (később fizetős)
}

enum JobListingStatus {
  DRAFT = 'draft',                // Munkaadó még nem küldte el
  PENDING = 'pending',            // Validálásra vár
  ACTIVE = 'active',              // Aktív hirdetés
  CLOSED = 'closed',              // Lezárt (munka betöltve)
  EXPIRED = 'expired',            // Lejárt
  REJECTED = 'rejected'           // Admin elutasította
}
```

**Üzleti logika:**

**Automatikus lejárat beállítása:**
```typescript
function setAutoExpiry(job: JobListing): Date {
  const createdAt = job.createdAt;
  
  if (job.endDate) {
    // Ha van end date, 7 nappal utána járjon le
    return new Date(job.endDate.getTime() + 7 * 24 * 60 * 60 * 1000);
  }
  
  // Alapértelmezés: 30 nap a létrehozástól
  return new Date(createdAt.getTime() + 30 * 24 * 60 * 60 * 1000);
}
```

**Státusz automatikus frissítés (cron job):**
```typescript
async function updateExpiredJobs() {
  const now = new Date();
  
  // Lejárt hirdetések
  await strapi.db.query('api::job-listing.job-listing').updateMany({
    where: {
      expiresAt: { $lt: now },
      status: 'active',
    },
    data: {
      status: 'expired',
    },
  });
}
```

---

### 1.6 Application

```typescript
interface Application {
  id: number;
  madrih: Madrih;                 // Many-to-one
  jobListing: JobListing;         // Many-to-one
  
  // Jelentkezési adatok
  coverLetter?: string;           // Max 1000 karakter
  attachments?: Media[];          // Opcionális csatolmányok
  
  // Státusz
  status: ApplicationStatus;
  
  // Időbélyegek
  appliedAt: Date;                // Jelentkezés időpontja
  viewedAt?: Date;                // Munkaadó megnézte
  respondedAt?: Date;             // Munkaadó válaszolt
  
  // Munkaadói megjegyzések (privát)
  employerNotes?: string;
  
  // Kapcsolat
  rating?: Rating;                // One-to-one (munka után)
  
  createdAt: Date;
  updatedAt: Date;
}

enum ApplicationStatus {
  SUBMITTED = 'submitted',        // Elküldve
  VIEWED = 'viewed',              // Munkaadó megnézte
  SHORTLISTED = 'shortlisted',    // Szűkített körben
  ACCEPTED = 'accepted',          // Elfogadva
  REJECTED = 'rejected'           // Elutasítva
}
```

**Unique constraint:**
- Egy madrih egy állásra csak egyszer jelentkezhet
- Composite unique: `(madrih_id, job_listing_id)`

**Jelentkezési limitek státusz szerint:**
- **NOT_MADRIH (Még nem madrih)**: Maximum 1 aktív jelentkezés
- **TRAINEE (Képzős)**: Maximum 3 aktív jelentkezés
- **ACTIVE (Aktív)**: Korlátlan aktív jelentkezés
- **VETERAN_TEMP (Veterán ideiglenes)**: Maximum 3 aktív jelentkezés
- **VETERAN (Veterán)**: Maximum 3 aktív jelentkezés

**Üzleti logika:**

**Jelentkezési limit ellenőrzés:**
```typescript
async function canApplyToJob(madrih: Madrih, jobListing: JobListing): Promise<boolean> {
  // Aktív jelentkezések száma (SUBMITTED, VIEWED, SHORTLISTED, ACCEPTED)
  const activeApplications = await strapi.db.query('api::application.application').count({
    where: {
      madrih: madrih.id,
      status: { $in: ['submitted', 'viewed', 'shortlisted', 'accepted'] },
    },
  });
  
  // Limitek státusz szerint
  const limits = {
    'not-madrih': 1,
    'trainee': 3,
    'active': Infinity,
    'veteran-temp': 3,
    'veteran': 3,
  };
  
  const limit = limits[madrih.status];
  
  if (activeApplications >= limit) {
    throw new Error(`Elérted a maximális aktív jelentkezések számát (${limit})`);
  }
  
  return true;
}
```

**Értesítések küldése:**
```typescript
// Új jelentkezéskor
async function onApplicationCreated(application: Application) {
  // Email munkaadónak
  await sendEmail({
    to: application.jobListing.contactEmail,
    subject: 'Új jelentkezés a hirdetésedre',
    template: 'new-application',
    data: {
      jobTitle: application.jobListing.title,
      madrihName: `${application.madrih.firstName} ${application.madrih.lastName}`,
      applicationUrl: `${FRONTEND_URL}/employer/jobs/${application.jobListing.id}`,
    },
  });
}

// Státusz változáskor és kapcsolati adatok megosztása
async function onApplicationStatusChanged(application: Application, oldStatus: string) {
  // Ha ACCEPTED-re váltott, mindenki értesítést kap
  if (application.status === 'accepted') {
    // Kiválasztott jelölt(ek) értesítése
    await sendEmail({
      to: application.madrih.user.email,
      subject: 'Gratulálunk! Kiválasztottak az állásra',
      template: 'application-accepted',
      data: {
        jobTitle: application.jobListing.title,
        employerName: application.jobListing.contactName,
        employerEmail: application.jobListing.contactEmail,
        employerPhone: application.jobListing.contactPhone,
        jobUrl: `${FRONTEND_URL}/jobs/${application.jobListing.id}`,
      },
    });
    
    // NEM kiválasztott jelöltek értesítése
    const allApplications = await strapi.db.query('api::application.application').findMany({
      where: {
        jobListing: application.jobListing.id,
        status: { $in: ['submitted', 'viewed', 'shortlisted'] },
      },
      populate: ['madrih', 'madrih.user'],
    });
    
    for (const app of allApplications) {
      if (app.id !== application.id) {
        await sendEmail({
          to: app.madrih.user.email,
          subject: 'Frissítés a jelentkezéseddel kapcsolatban',
          template: 'application-not-selected',
          data: {
            jobTitle: application.jobListing.title,
            message: 'A pozíciót betöltötték. Köszönjük a jelentkezésedet!',
          },
        });
      }
    }
  }
  
  if (application.status === 'rejected') {
    await sendEmail({
      to: application.madrih.user.email,
      subject: 'Frissítés a jelentkezéseddel kapcsolatban',
      template: 'application-status-update',
      data: {
        jobTitle: application.jobListing.title,
        status: 'rejected',
      },
    });
  }
}

// Kapcsolati adatok API endpoint (csak kiválasztott jelölteknek)
async function getEmployerContactInfo(applicationId: number, userId: number) {
  const application = await strapi.db.query('api::application.application').findOne({
    where: { id: applicationId },
    populate: ['madrih', 'madrih.user', 'jobListing', 'jobListing.employer'],
  });
  
  // Csak akkor látható, ha ez a madrih jelöltje ÉS ki lett választva
  if (application.madrih.user.id !== userId || application.status !== 'accepted') {
    throw new Error('Hozzáférés megtagadva');
  }
  
  return {
    contactName: application.jobListing.contactName,
    contactEmail: application.jobListing.contactEmail,
    contactPhone: application.jobListing.contactPhone,
  };
}
```

---

### 1.7 Rating (Kölcsönös értékelési rendszer)

```typescript
interface Rating {
  id: number;
  
  // Kapcsolatok
  application: Application;       // Many-to-one - melyik munkához tartozik
  jobListing: JobListing;         // Many-to-one
  
  // Értékelő és értékelt
  raterType: RaterType;           // Ki értékeli: 'employer' vagy 'madrih'
  raterId: number;                // User ID aki értékelt
  
  // Értékelés
  rating: number;                 // 1-5 csillag, kötelező
  review?: string;                // Rövid szöveges értékelés a közös munkáról, max 500 karakter
  wouldRecommend: boolean;        // Ajánlaná-e másoknak?
  
  // Státusz
  isPublic: boolean;              // Nyilvános-e az értékelés (default: true)
  isVerified: boolean;            // Admin hitelesítette (default: true MVP-ben)
  
  // Admin moderáció
  isFlagged: boolean;             // Jelentve lett
  flagReason?: string;
  moderatedBy?: User;
  
  createdAt: Date;
  updatedAt: Date;
}

enum RaterType {
  EMPLOYER = 'employer',          // Munkaadó értékeli a madriht
  MADRIH = 'madrih'               // Madrih értékeli a munkaadót
}
```

**Unique constraint:**
- Egy alkalmazáshoz egy értékelés típusonként (employer és madrih külön-külön értékelhet)
- Composite unique: `(application_id, rater_type)`

**Üzleti logika:**

**Értékelési emlékeztetők:**
```typescript
// Munka befejezése után +1 nap
async function sendRatingReminders(application: Application) {
  const jobEndDate = application.jobListing.endDate || new Date();
  const reminderDate = new Date(jobEndDate.getTime() + 24 * 60 * 60 * 1000);
  
  // Email mindkét félnek
  await sendEmail({
    to: application.madrih.user.email,
    subject: 'Értékeld a munkaadót!',
    template: 'rating-request-madrih',
    data: {
      jobTitle: application.jobListing.title,
      employerName: application.jobListing.employer.contactPerson,
      ratingUrl: `${FRONTEND_URL}/applications/${application.id}/rate`,
    },
  });
  
  await sendEmail({
    to: application.jobListing.employer.user.email,
    subject: 'Értékeld a madriht!',
    template: 'rating-request-employer',
    data: {
      jobTitle: application.jobListing.title,
      madrihName: `${application.madrih.firstName} ${application.madrih.lastName}`,
      ratingUrl: `${FRONTEND_URL}/applications/${application.id}/rate`,
    },
  });
}

// +4 nap: Első emlékeztető (ha nem értékelt)
// +8 nap: Utolsó emlékeztető (ha még mindig nem értékelt)
async function sendRatingReminderFollowup(application: Application, attempt: number) {
  // Ellenőrzi, hogy értékelt-e már
  const existingRatings = await strapi.db.query('api::rating.rating').findMany({
    where: { application: application.id },
  });
  
  const employerRated = existingRatings.some(r => r.raterType === 'employer');
  const madrihRated = existingRatings.some(r => r.raterType === 'madrih');
  
  if (!madrihRated) {
    await sendEmail({
      to: application.madrih.user.email,
      subject: 'Emlékeztető: Értékeld a munkaadót!',
      template: 'rating-reminder-madrih',
      data: { /* ... */ },
    });
  }
  
  if (!employerRated) {
    await sendEmail({
      to: application.jobListing.employer.user.email,
      subject: 'Emlékeztető: Értékeld a madriht!',
      template: 'rating-reminder-employer',
      data: { /* ... */ },
    });
  }
}
```

**Átlagértékelés számítása (Madrih):**
```typescript
async function recalculateMadrihAverageRating(madrihId: number) {
  const ratings = await strapi.db.query('api::rating.rating').findMany({
    where: {
      raterType: 'employer',
      application: {
        madrih: { id: madrihId },
      },
      isPublic: true,
    },
    populate: ['application'],
  });
  
  if (ratings.length === 0) return 0;
  
  const sum = ratings.reduce((acc, r) => acc + r.rating, 0);
  const average = sum / ratings.length;
  
  // Frissítés a madrih profilban
  await strapi.db.query('api::madrih.madrih').update({
    where: { id: madrihId },
    data: { averageRating: Math.round(average * 10) / 10 },
  });
  
  return average;
}
```

**Átlagértékelés számítása (Munkaadó):**
```typescript
async function recalculateEmployerAverageRating(employerId: number) {
  const ratings = await strapi.db.query('api::rating.rating').findMany({
    where: {
      raterType: 'madrih',
      application: {
        jobListing: {
          employer: { id: employerId },
        },
      },
      isPublic: true,
    },
    populate: ['application', 'application.jobListing'],
  });
````
  
  if (ratings.length === 0) {
    return 0;
  }
  
  const sum = ratings.reduce((acc, r) => acc + r.rating, 0);
  const average = sum / ratings.length;
  
  await strapi.entityService.update('api::madrih.madrih', madrihId, {
    data: { averageRating: Math.round(average * 10) / 10 }, // 1 tizedesjegy
  });
  
  return average;
}
```

---

### 1.8 Configuration (Admin-editable enums és kategóriák - v1.5)

```typescript
interface Configuration {
  id: number;
  
  // Kategória típus
  categoryType: ConfigCategoryType;  // Milyen típusú kategória
  
  // Értékek (lokalizált)
  values: ConfigValue[];             // JSON array of objects
  
  createdAt: Date;
  updatedAt: Date;
}

enum ConfigCategoryType {
  JOB_CATEGORIES = 'job_categories',          // Munka kategóriák
  TRAINING_PLACES = 'training_places',        // Képzés helye
  SKILLS = 'skills',                          // Skill library
  LANGUAGES = 'languages',                    // Nyelvek
  REGIONS = 'regions',                        // Régiók
  COMPENSATION_TYPES = 'compensation_types',  // Díjazás típusok
  JOB_TYPES = 'job_types',                    // Munka típusok
  LANGUAGE_LEVELS = 'language_levels'         // Nyelvi szintek (A1-C2)
}

// JSON structure for values
interface ConfigValue {
  key: string;                    // Egyedi azonosító, pl. "camp_leadership"
  translations: {                 // Fordítások minden aktív nyelvhez
    [languageCode: string]: string; // pl. { "hu": "Táborvezetés", "en": "Camp Leadership" }
  };
  order: number;                  // Sorrend (drag-and-drop admin UI)
  active: boolean;                // Aktív-e (inaktívak nem jelennek meg dropdown-okban)
  metadata?: {                    // Opcionális extra adatok
    category?: string;            // pl. skills esetén: "leadership", "arts", "technical"
    icon?: string;                // Opcionális ikon URL
  };
}
```

**Példa Configuration rekord (Job Categories):**
```json
{
  "id": 1,
  "categoryType": "job_categories",
  "values": [
    {
      "key": "camp_leadership",
      "translations": {
        "hu": "Táborvezetés",
        "en": "Camp Leadership"
      },
      "order": 1,
      "active": true
    },
    {
      "key": "event_organization",
      "translations": {
        "hu": "Rendezvényszervezés",
        "en": "Event Organization"
      },
      "order": 2,
      "active": true
    },
    {
      "key": "childcare",
      "translations": {
        "hu": "Gyerekfelügyelet (bébiszitter)",
        "en": "Childcare (Babysitting)"
      },
      "order": 3,
      "active": true
    }
  ],
  "createdAt": "2025-12-25T10:00:00.000Z",
  "updatedAt": "2025-12-25T12:30:00.000Z"
}
```

**Üzleti logika:**

**Configuration értékek lekérdezése:**
```typescript
async function getConfigValues(categoryType: ConfigCategoryType, languageCode: string = 'hu') {
  const config = await strapi.db.query('api::configuration.configuration').findOne({
    where: { categoryType },
  });
  
  if (!config) {
    throw new Error(`Configuration not found for ${categoryType}`);
  }
  
  // Csak aktív értékek, rendezve order szerint
  const activeValues = config.values
    .filter(v => v.active)
    .sort((a, b) => a.order - b.order)
    .map(v => ({
      key: v.key,
      label: v.translations[languageCode] || v.translations['en'] || v.key,
      metadata: v.metadata,
    }));
  
  return activeValues;
}
```

**Configuration érték hozzáadása (Admin only):**
```typescript
async function addConfigValue(categoryType: ConfigCategoryType, newValue: Partial<ConfigValue>) {
  const config = await strapi.db.query('api::configuration.configuration').findOne({
    where: { categoryType },
  });
  
  // Validáció: key egyedi?
  const keyExists = config.values.some(v => v.key === newValue.key);
  if (keyExists) {
    throw new Error(`Key "${newValue.key}" már létezik ebben a kategóriában`);
  }
  
  // Új érték hozzáadása
  const updatedValues = [
    ...config.values,
    {
      key: newValue.key,
      translations: newValue.translations,
      order: config.values.length + 1, // Legvégére
      active: true,
      metadata: newValue.metadata || {},
    },
  ];
  
  await strapi.db.query('api::configuration.configuration').update({
    where: { id: config.id },
    data: { values: updatedValues },
  });
  
  return updatedValues;
}
```

**Configuration érték szerkesztése:**
```typescript
async function updateConfigValue(categoryType: ConfigCategoryType, key: string, updates: Partial<ConfigValue>) {
  const config = await strapi.db.query('api::configuration.configuration').findOne({
    where: { categoryType },
  });
  
  const valueIndex = config.values.findIndex(v => v.key === key);
  if (valueIndex === -1) {
    throw new Error(`Key "${key}" nem található`);
  }
  
  // Frissítés
  config.values[valueIndex] = {
    ...config.values[valueIndex],
    ...updates,
  };
  
  await strapi.db.query('api::configuration.configuration').update({
    where: { id: config.id },
    data: { values: config.values },
  });
  
  return config.values[valueIndex];
}
```

**Configuration érték törlése (csak ha nincs használatban):**
```typescript
async function deleteConfigValue(categoryType: ConfigCategoryType, key: string) {
  // Ellenőrzés: használatban van-e?
  const isInUse = await checkIfConfigValueInUse(categoryType, key);
  
  if (isInUse) {
    throw new Error(`Key "${key}" használatban van. Először inaktiváld, majd később töröld.`);
  }
  
  const config = await strapi.db.query('api::configuration.configuration').findOne({
    where: { categoryType },
  });
  
  const updatedValues = config.values.filter(v => v.key !== key);
  
  await strapi.db.query('api::configuration.configuration').update({
    where: { id: config.id },
    data: { values: updatedValues },
  });
  
  return true;
}

async function checkIfConfigValueInUse(categoryType: ConfigCategoryType, key: string): Promise<boolean> {
  // Példa: Job categories esetén ellenőrzi, hogy van-e JobListing ezzel a kategóriával
  if (categoryType === ConfigCategoryType.JOB_CATEGORIES) {
    const count = await strapi.db.query('api::job-listing.job-listing').count({
      where: { category: key },
    });
    return count > 0;
  }
  
  // További ellenőrzések más kategóriákra...
  
  return false;
}
```

---

## 2. API Endpoints specifikáció

### 2.1 Autentikáció

Minden védett endpoint a Clerk JWT tokent várja:
```
Authorization: Bearer <clerk_jwt_token>
```

### 2.2 Public Endpoints

#### GET `/api/madrichim/public`
Madrih galéria (validált profilok)

**Query params:**
```typescript
interface MadrihQueryParams {
  filters?: {
    status?: MadrihStatus | MadrihStatus[];
    strengths?: number[];         // Skill ID-k
    languages?: string[];
    minRating?: number;
  };
  sort?: string;                  // pl. 'averageRating:desc'
  pagination?: {
    page?: number;
    pageSize?: number;            // Max 100
  };
}
```

**Response:**
```typescript
interface MadrihListResponse {
  data: MadrihPublicProfile[];
  meta: {
    pagination: {
      page: number;
      pageSize: number;
      pageCount: number;
      total: number;
    };
  };
}

interface MadrihPublicProfile {
  id: number;
  firstName: string;
  lastName: string;
  profilePicture?: { url: string };
  bio?: string;
  status: MadrihStatus;
  strengths: { id: number; name: string }[];
  languages: Language[];
  averageRating: number;
  totalRatings: number;
}
```

#### GET `/api/madrichim/public/:id`
Madrih nyilvános profil részletei

**Response:**
```typescript
interface MadrihDetailResponse {
  data: MadrihPublicProfile & {
    trainingYear?: number;
    trainingPlace?: TrainingPlace;
    civilSkills?: string[];
    ratings: PublicRating[];      // Utolsó 5 nyilvános értékelés
  };
}

interface PublicRating {
  rating: number;
  review?: string;
  createdAt: Date;
  employerName: string;           // Anonimizált vagy valós
  jobTitle: string;
}
```

#### GET `/api/job-listings/public`
Nyilvános álláslistázás

**Query params:**
```typescript
interface JobQueryParams {
  filters?: {
    category?: JobCategory | JobCategory[];
    jobType?: JobType;
    minCompensation?: number;
    startDateFrom?: string;       // ISO date
    startDateTo?: string;
    requiredSkills?: number[];    // Skill ID-k
    location?: string;
    isRemote?: boolean;
  };
  sort?: string;                  // pl. 'publishedAt:desc'
  pagination?: {
    page?: number;
    pageSize?: number;
  };
}
```

**Response:**
```typescript
interface JobListResponse {
  data: JobListingPublic[];
  meta: {
    pagination: PaginationMeta;
  };
}

interface JobListingPublic {
  id: number;
  title: string;
  description: string;            // Truncated to 200 chars
  category: JobCategory;
  jobType: JobType;
  startDate?: Date;
  endDate?: Date;
  compensationType: CompensationType;
  compensationAmount: number;
  location?: string;
  isRemote: boolean;
  requiredSkills: { id: number; name: string }[];
  employerName: string;
  publishedAt: Date;
  applicationCount?: number;      // Csak ha munkaadó kéri
}
```

#### GET `/api/job-listings/public/:id`
Állás részletei

**Response:**
```typescript
interface JobDetailResponse {
  data: JobListingPublic & {
    description: string;          // Full description
    duration?: string;
    isFlexible: boolean;
    requiredLanguages?: string[];
    minimumExperience?: string;
    otherRequirements?: string;
    contactName: string;
    contactEmail: string;
    contactPhone?: string;
    employer: {
      id: number;
      type: EmployerType;
      companyName?: string;
      description?: string;
      totalJobsPosted: number;
    };
  };
}
```

#### GET `/api/skills`
Összes elérhető skill (referencia adat)

**Response:**
```typescript
interface SkillListResponse {
  data: Skill[];
}
```

---

### 2.3 Madrih Endpoints

#### GET `/api/madrichim/me`
Saját profil

**Auth:** Madrih role

**Response:**
```typescript
interface MadrihMeResponse {
  data: Madrih;                   // Teljes profil minden mezővel
}
```

#### PUT `/api/madrichim/me`
Profil szerkesztése

**Auth:** Madrih role

**Body:**
```typescript
interface UpdateMadrihProfile {
  firstName?: string;
  lastName?: string;
  phoneNumber?: string;
  profilePicture?: number;        // Media ID
  bio?: string;
  trainingYear?: number;
  trainingPlace?: TrainingPlace;
  activeYears?: ActiveYear[];
  strengths?: number[];           // Skill IDs
  civilSkills?: string[];
  languages?: Language[];
}
```

**Response:**
```typescript
interface MadrihUpdateResponse {
  data: Madrih;
  message: string;
}
```

#### POST `/api/applications`
Jelentkezés állásra

**Auth:** Madrih role

**Body:**
```typescript
interface CreateApplication {
  jobListingId: number;
  coverLetter?: string;
  attachments?: number[];         // Media IDs
}
```

**Response:**
```typescript
interface ApplicationResponse {
  data: Application;
  message: string;
}
```

**Validation:**
- Madrih nem jelentkezhet kétszer ugyanarra az állásra
- Állás státusza `active` kell legyen
- Madrih státusza megfelelő kell legyen (visibility alapján)

#### GET `/api/applications/me`
Saját jelentkezések

**Auth:** Madrih role

**Query params:**
```typescript
interface MyApplicationsQuery {
  filters?: {
    status?: ApplicationStatus[];
  };
  sort?: string;
  pagination?: PaginationParams;
}
```

**Response:**
```typescript
interface MyApplicationsResponse {
  data: (Application & {
    jobListing: JobListingPublic;
  })[];
  meta: { pagination: PaginationMeta };
}
```

---

### 2.4 Employer Endpoints

#### GET `/api/employers/me`
Saját employer profil

**Auth:** Employer role

#### PUT `/api/employers/me`
Employer profil szerkesztése

**Auth:** Employer role

#### POST `/api/job-listings`
Új állás feladása

**Auth:** Employer role

**Body:**
```typescript
interface CreateJobListing {
  title: string;
  description: string;
  category: JobCategory;
  jobType: JobType;
  startDate?: string;             // ISO date
  endDate?: string;
  duration?: string;
  isFlexible: boolean;
  location?: string;
  isRemote: boolean;
  compensationType: CompensationType;
  compensationAmount: number;
  paymentMethod?: string;
  requiredSkills: number[];       // Skill IDs
  requiredLanguages?: string[];
  minimumExperience?: string;
  otherRequirements?: string;
  visibility: JobVisibility;
  contactName: string;
  contactEmail: string;
  contactPhone?: string;
  preferredContactMethod?: 'email' | 'phone' | 'both';
}
```

**Response:**
```typescript
interface CreateJobResponse {
  data: JobListing;
  message: string;                // "Hirdetés elküldve validálásra"
}
```

**Validation:**
- Title: min 10, max 100 karakter
- Description: min 50, max 5000 karakter
- Compensation > 0
- Ha jobType !== 'one-time', akkor endDate kötelező

#### PUT `/api/job-listings/:id`
Állás szerkesztése

**Auth:** Employer role (csak saját hirdetés)

#### DELETE `/api/job-listings/:id`
Állás törlése

**Auth:** Employer role (csak saját hirdetés)

**Note:** Csak `draft` vagy `pending` státuszú hirdetést lehet törölni

#### GET `/api/job-listings/my`
Saját hirdetések

**Auth:** Employer role

**Response:**
```typescript
interface MyJobsResponse {
  data: (JobListing & {
    applicationCount: number;
    newApplicationCount: number;  // `submitted` státuszúak
  })[];
}
```

#### GET `/api/job-listings/:id/applications`
Hirdetésre érkezett jelentkezések

**Auth:** Employer role (csak saját hirdetés)

**Response:**
```typescript
interface JobApplicationsResponse {
  data: (Application & {
    madrih: MadrihPublicProfile & {
      phoneNumber?: string;       // Ha jelentkezett
      activeYears: ActiveYear[];
    };
  })[];
}
```

#### PUT `/api/applications/:id/status`
Jelentkezés státuszának módosítása

**Auth:** Employer role

**Body:**
```typescript
interface UpdateApplicationStatus {
  status: ApplicationStatus;
  employerNotes?: string;
}
```

**Response:**
```typescript
interface ApplicationStatusResponse {
  data: Application;
  message: string;
}
```

**Side effects:**
- Ha `accepted`, akkor az állás státusza `closed`-ra vált
- Email értesítés a madrihnak

#### POST `/api/ratings`
Madrih értékelése munka után

**Auth:** Employer role

**Body:**
```typescript
interface CreateRating {
  madrihId: number;
  jobListingId: number;
  rating: number;                 // 1-5
  review?: string;
  wouldRecommend: boolean;
  categoryRatings?: CategoryRatings;
}
```

**Response:**
```typescript
interface RatingResponse {
  data: Rating;
  message: string;
}
```

**Validation:**
- Csak `accepted` státuszú applicationt lehet értékelni
- Csak egyszer lehet értékelni (unique constraint)

---

### 2.5 Admin Endpoints

#### GET `/api/admin/stats`
Platform statisztikák

**Auth:** Admin role

**Response:**
```typescript
interface AdminStatsResponse {
  data: {
    users: {
      total: number;
      madrichim: number;
      employers: number;
      newThisMonth: number;
    };
    madrichim: {
      total: number;
      byStatus: Record<MadrihStatus, number>;
      pendingValidation: number;
      validated: number;
    };
    jobs: {
      total: number;
      active: number;
      pending: number;
      closedThisMonth: number;
      byCategory: Record<JobCategory, number>;
    };
    applications: {
      total: number;
      thisMonth: number;
      successRate: number;          // accepted / total
      avgResponseTime: number;      // hours
    };
    ratings: {
      total: number;
      averageRating: number;
      distribution: Record<1 | 2 | 3 | 4 | 5, number>;
    };
  };
}
```

#### GET `/api/admin/madrichim/pending`
Validálásra váró madrih profilok

**Auth:** Admin role

**Response:**
```typescript
interface PendingMadrichimResponse {
  data: Madrih[];
}
```

#### PUT `/api/admin/madrichim/:id/validate`
Madrih profil jóváhagyása

**Auth:** Admin role

**Body:**
```typescript
interface ValidateMadrih {
  validationNotes?: string;
}
```

**Response:**
```typescript
interface ValidateResponse {
  data: Madrih;
  message: string;
}
```

**Side effects:**
- `isValidated = true`
- `validatedBy` beállítása
- Email értesítés a madrihnak

#### PUT `/api/admin/madrichim/:id/reject`
Madrih profil elutasítása

**Auth:** Admin role

**Body:**
```typescript
interface RejectMadrih {
  rejectionReason: string;        // Kötelező
}
```

**Side effects:**
- Email értesítés a madrihnak az indokkal
- Profil visszakerül draft állapotba

#### GET `/api/admin/job-listings/pending`
Validálásra váró hirdetések

**Auth:** Admin role

#### PUT `/api/admin/job-listings/:id/validate`
Hirdetés jóváhagyása

**Auth:** Admin role

**Side effects:**
- `status = 'active'`
- `publishedAt` beállítása
- Email értesítés a munkaadónak
- Értesítés a releváns madrihoknak (matching skills)

#### PUT `/api/admin/job-listings/:id/reject`
Hirdetés elutasítása

**Auth:** Admin role

**Body:**
```typescript
interface RejectJob {
  rejectionReason: string;
}
```

#### GET `/api/admin/users`
Felhasználó kezelés

**Auth:** Admin role

**Query params:**
```typescript
interface AdminUsersQuery {
  filters?: {
    role?: 'madrih' | 'employer' | 'admin';
    search?: string;              // Név vagy email
  };
  pagination?: PaginationParams;
}
```

#### PUT `/api/admin/users/:id/role`
Felhasználó szerepkör módosítása

**Auth:** Admin role

**Body:**
```typescript
interface UpdateUserRole {
  role: 'madrih' | 'employer' | 'admin';
}
```

#### PUT `/api/admin/madrichim/:id/status`
Madrih státusz manuális módosítása

**Auth:** Admin role

**Body:**
```typescript
interface UpdateMadrihStatus {
  status: MadrihStatus;
  statusExpiresAt?: string;       // ISO date, csak ha 'active'
}
```

---

## 3. Error Responses

Minden error esetén egységes formátum:

```typescript
interface ErrorResponse {
  error: {
    status: number;               // HTTP status code
    name: string;                 // Error type
    message: string;              // Felhasználóbarát hibaüzenet
    details?: any;                // További részletek (pl. validation errors)
  };
}
```

**Példák:**

**400 Bad Request - Validation error:**
```json
{
  "error": {
    "status": 400,
    "name": "ValidationError",
    "message": "Validation failed",
    "details": {
      "errors": [
        {
          "path": ["title"],
          "message": "A cím legalább 10 karakter hosszú kell legyen"
        }
      ]
    }
  }
}
```

**401 Unauthorized:**
```json
{
  "error": {
    "status": 401,
    "name": "UnauthorizedError",
    "message": "Invalid or missing authentication token"
  }
}
```

**403 Forbidden:**
```json
{
  "error": {
    "status": 403,
    "name": "ForbiddenError",
    "message": "You don't have permission to perform this action"
  }
}
```

**404 Not Found:**
```json
{
  "error": {
    "status": 404,
    "name": "NotFoundError",
    "message": "Resource not found"
  }
}
```

**409 Conflict:**
```json
{
  "error": {
    "status": 409,
    "name": "ConflictError",
    "message": "Már jelentkeztél erre az állásra"
  }
}
```

**500 Internal Server Error:**
```json
{
  "error": {
    "status": 500,
    "name": "InternalServerError",
    "message": "Something went wrong. Please try again later."
  }
}
```

---

## 4. Webhooks & Background Jobs

### 4.1 Clerk Webhooks

**User created webhook:**
```typescript
// POST /api/webhooks/clerk/user-created
async function handleUserCreated(event: ClerkWebhookEvent) {
  const { id, email_addresses, first_name, last_name } = event.data;
  
  // Create user in Strapi
  await strapi.db.query('plugin::users-permissions.user').create({
    data: {
      clerkId: id,
      email: email_addresses[0].email_address,
      username: email_addresses[0].email_address,
      confirmed: true,
    },
  });
}
```

**User updated webhook:**
```typescript
// Szinkronizálja az email vagy név változásokat
```

### 4.2 Scheduled Jobs (Cron)

**Állások lejáratának ellenőrzése (naponta):**
```typescript
// cron: '0 0 * * *' (éjfélkor)
async function checkExpiredJobs() {
  const now = new Date();
  
  await strapi.db.query('api::job-listing.job-listing').updateMany({
    where: {
      expiresAt: { $lt: now },
      status: 'active',
    },
    data: { status: 'expired' },
  });
}
```

**Aktív státusz lejáratának ellenőrzése (hetente):**
```typescript
// cron: '0 0 * * 0' (vasárnap éjfélkor)
async function checkMadrihStatusExpiry() {
  const now = new Date();
  
  await strapi.db.query('api::madrih.madrih').updateMany({
    where: {
      status: 'active',
      statusExpiresAt: { $lt: now },
    },
    data: { status: 'veteran-temp' },
  });
  
  // Email értesítés a madrihoknak a státusz frissítésről
}
```

**Értékelési emlékeztető küldése (hetente):**
```typescript
// cron: '0 10 * * 1' (hétfő 10:00)
async function sendRatingReminders() {
  // Lekérdezni az accepted applicationöket, ahol még nincs rating
  const applications = await strapi.db.query('api::application.application').findMany({
    where: {
      status: 'accepted',
      rating: null,
      respondedAt: {
        $lt: new Date(Date.now() - 7 * 24 * 60 * 60 * 1000), // 1 hete elfogadva
      },
    },
    populate: ['employer.user', 'madrih', 'jobListing'],
  });
  
  // Email küldése a munkaadóknak
  for (const app of applications) {
    await sendEmail({
      to: app.employer.user.email,
      subject: 'Értékeld a madrihot',
      template: 'rating-reminder',
      data: {
        madrihName: `${app.madrih.firstName} ${app.madrih.lastName}`,
        jobTitle: app.jobListing.title,
        ratingUrl: `${FRONTEND_URL}/employer/rate/${app.id}`,
      },
    });
  }
}
```

---

**Dokumentum vége**
