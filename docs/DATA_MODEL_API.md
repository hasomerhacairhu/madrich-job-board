# Data Model & API Specification
## Madrih Job Board Platform

**Verzió:** 1.5  
**Dátum:** 2025-12-25

---

## 1. Adatmodell részletes specifikáció

### 1.1 User (Strapi Users & Permissions Plugin)

**Strapi Users & Permissions Plugin által kezelt mezők:**
```typescript
interface User {
  id: number;
  username: string;              // Unique username
  email: string;                 // Email (unique)
  password: string;              // Hashed password
  confirmed: boolean;            // Email confirmed
  blocked: boolean;              // Account blocked
  role: StrapiRole;              // Strapi Users & Permissions plugin role (Madrih, Employer, Dual, Admin)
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
- `username`: kötelező, unique, string (min 3, max 50 karakter)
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
  dateOfBirth: Date;              // Kötelező, születési dátum
  age: number;                    // Számított mező (auto-calculated from dateOfBirth)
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
  strengths: string[];            // Madrihi készség slug-ok (JSON array, pl. ["group-leadership", "camp-leadership"])
  civilSkills: string[];          // Civil képesség slug-ok (JSON array, pl. ["microsoft-office", "photoshop"])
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
  NOT_MADRIH = 'not-madrih',      // i18n key: madrih_status.not_madrih
  TRAINEE = 'trainee',            // i18n key: madrih_status.trainee
  ACTIVE = 'active',              // i18n key: madrih_status.active
  VETERAN_TEMP = 'veteran-temp',  // i18n key: madrih_status.veteran_temp
  VETERAN = 'veteran'             // i18n key: madrih_status.veteran
}

// i18n fordítások:
// hu/madrih_status.json: { "not_madrih": "Még nem madrih", "trainee": "Képzős", "active": "Aktív", "veteran_temp": "Veterán (ideiglenes)", "veteran": "Veterán" }
// en/madrih_status.json: { "not_madrih": "Not a Madrih", "trainee": "Trainee", "active": "Active", "veteran_temp": "Veteran (Temporary)", "veteran": "Veteran" }

enum TrainingPlace {
  SZARVAS = 'szarvas',            // i18n key: training_places.szarvas
  SOMER = 'somer',                // i18n key: training_places.somer
  HANOAR = 'hanoar',              // i18n key: training_places.hanoar
  SAHAR = 'sahar',                // i18n key: training_places.sahar
  OTHER = 'other'                 // i18n key: training_places.other
}

// i18n fordítások:
// hu/training_places.json: { "szarvas": "Szarvas", "somer": "Somer", "hanoar": "Hánoár", "sahar": "Sáhár", "other": "Egyéb" }
// en/training_places.json: { "szarvas": "Szarvas", "somer": "Somer", "hanoar": "Hanoar", "sahar": "Sahar", "other": "Other" }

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
  A1 = 'A1',                      // i18n key: language_levels.a1
  A2 = 'A2',                      // i18n key: language_levels.a2
  B1 = 'B1',                      // i18n key: language_levels.b1
  B2 = 'B2',                      // i18n key: language_levels.b2
  C1 = 'C1',                      // i18n key: language_levels.c1
  C2 = 'C2'                       // i18n key: language_levels.c2
}

// i18n fordítások:
// hu/language_levels.json: { "a1": "A1 - Kezdő", "a2": "A2 - Alapfok", "b1": "B1 - Középfok", "b2": "B2 - Felső középfok", "c1": "C1 - Haladó", "c2": "C2 - Felsőfok" }
// en/language_levels.json: { "a1": "A1 - Beginner", "a2": "A2 - Elementary", "b1": "B1 - Intermediate", "b2": "B2 - Upper Intermediate", "c1": "C1 - Advanced", "c2": "C2 - Proficient" }
```

**Üzleti logika:**

**Profil teljességének számítása:**
```typescript
function calculateProfileCompleteness(madrih: Madrih): boolean {
  const requiredFields = [
    madrih.firstName,
    madrih.lastName,
    madrih.dateOfBirth,
    madrih.profilePicture,
    madrih.trainingYear,
    madrih.trainingPlace,
    madrih.strengths.length > 0,
    madrih.languages.length > 0,
  ];
  
  return requiredFields.every(field => !!field);
}

function calculateAge(dateOfBirth: Date): number {
  const today = new Date();
  const birthDate = new Date(dateOfBirth);
  let age = today.getFullYear() - birthDate.getFullYear();
  const monthDiff = today.getMonth() - birthDate.getMonth();
  
  if (monthDiff < 0 || (monthDiff === 0 && today.getDate() < birthDate.getDate())) {
    age--;
  }
  
  return age;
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
// MADRIHI KÉSZSÉGEK (20-40 elem, fix lista)
interface MadrihSkill {
  id: number;
  slug: string;                   // Kötelező, unique, angol alapú azonosító, pl. "group-leadership"
  translationKey: string;         // i18n kulcs, pl. "madrih_skills.group_leadership"
  description?: string;           // Rövid leírás (opcionális)
  icon?: string;                  // Ikon név (pl. Lucide icon name)
  order: number;                  // Megjelenítési sorrend
  
  createdAt: Date;
  updatedAt: Date;
}

// CIVIL KÉPESSÉGEK (széles lista, változó)
interface CivilSkill {
  id: number;
  slug: string;                   // Kötelező, unique, angol alapú azonosító, pl. "microsoft-office"
  translationKey: string;         // i18n kulcs, pl. "civil_skills.microsoft_office"
  
  createdAt: Date;
  updatedAt: Date;
}

// Megjegyzés: Mindkét skill típus csak előre definiált listából választható.
// User nem hozhat létre saját skill-t.
// Ha új skill szükséges, admin hozzáadhatja a rendszerhez.
//
// Kapcsolat tárolás: MariaDB JSON array típussal slug-ok tömbjeként
// - Madrih.strengths: ["group-leadership", "camp-leadership"]
// - Madrih.civilSkills: ["microsoft-office", "photoshop"]
// - JobListing.requiredSkills: ["group-leadership"]
// Előnyök: Egyszerűbb adatmodell, nincs join table, gyorsabb lekérdezések
// MariaDB 10.2+ natívan támogatja JSON típust
//
// FONTOS: JSON array tárolás esetén nincs valódi DB kapcsolat!
// - MadrihSkill és CivilSkill táblák NEM tartalmaznak kapcsolati mezőket
// - A kapcsolat logikai: slug-ok tömbje a Madrih/JobListing táblákban
// - Lekérdezés: JSON_CONTAINS() függvénnyel
// - Skill listák: Külön API endpoint-ok (GET /api/madrih-skills, /api/civil-skills)

// i18n fordítások (frontend i18n fájlokban):
// hu/skills.json:
// {
//   "group_leadership": "Csoportvezetés",
//   "conflict_resolution": "Konfliktuskezelés",
//   ...
// }
//
// en/skills.json:
// {
//   "group_leadership": "Group Leadership",
//   "conflict_resolution": "Conflict Resolution",
//   ...
// }

enum SkillCategory {
  LEADERSHIP = 'leadership',      // i18n key: skill_categories.leadership
  PROGRAMMING = 'programming',    // i18n key: skill_categories.programming
  SPORTS = 'sports',              // i18n key: skill_categories.sports
  ARTS = 'arts',                  // i18n key: skill_categories.arts
  MUSIC = 'music',                // i18n key: skill_categories.music
  CRAFTS = 'crafts',              // i18n key: skill_categories.crafts
  EDUCATION = 'education',        // i18n key: skill_categories.education
  TECHNICAL = 'technical',        // i18n key: skill_categories.technical
  LANGUAGE = 'language',          // i18n key: skill_categories.language
  OTHER = 'other'                 // i18n key: skill_categories.other
}

// i18n fordítások:
// hu/skill_categories.json: { "leadership": "Vezetés", "programming": "Programszervezés", ... }
// en/skill_categories.json: { "leadership": "Leadership", "programming": "Program Organization", ... }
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
  INDIVIDUAL = 'individual',      // i18n key: employer_types.individual
  ORGANIZATION = 'organization',  // i18n key: employer_types.organization
  BUSINESS = 'business'           // i18n key: employer_types.business
}

// i18n fordítások:
// hu/employer_types.json: { "individual": "Magánszemély", "organization": "Non-profit szervezet", "business": "Vállalkozás" }
// en/employer_types.json: { "individual": "Individual", "organization": "Non-profit Organization", "business": "Business" }

enum EmployerTier {
  BASIC = 'basic',                // i18n key: employer_tiers.basic
  SUBSCRIBER = 'subscriber',      // i18n key: employer_tiers.subscriber
  PARTNER = 'partner',            // i18n key: employer_tiers.partner
  DISCOUNTED = 'discounted'       // i18n key: employer_tiers.discounted
}

// i18n fordítások:
// hu/employer_tiers.json: { "basic": "Alap (ingyenes)", "subscriber": "Előfizető (Plus)", "partner": "Partner", "discounted": "Kedvezményes" }
// en/employer_tiers.json: { "basic": "Basic (Free)", "subscriber": "Subscriber (Plus)", "partner": "Partner", "discounted": "Discounted" }

enum SubscriptionStatus {
  ACTIVE = 'active',              // i18n key: subscription_status.active
  CANCELLED = 'cancelled',        // i18n key: subscription_status.cancelled
  EXPIRED = 'expired'             // i18n key: subscription_status.expired
}

// i18n fordítások:
// hu/subscription_status.json: { "active": "Aktív", "cancelled": "Lemondott", "expired": "Lejárt" }
// en/subscription_status.json: { "active": "Active", "cancelled": "Cancelled", "expired": "Expired" }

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
  requiredSkills: string[];       // Elvárt madrihi készség slug-ok (JSON array, pl. ["group-leadership"])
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
  CAMP_LEADERSHIP = 'camp-leadership',      // i18n key: job_categories.camp_leadership
  EVENT_ORGANIZATION = 'event-organization', // i18n key: job_categories.event_organization
  CHILDCARE = 'childcare',                   // i18n key: job_categories.childcare
  TUTORING = 'tutoring',                     // i18n key: job_categories.tutoring
  TRANSLATION = 'translation',               // i18n key: job_categories.translation
  ADMINISTRATION = 'administration',         // i18n key: job_categories.administration
  PROGRAM_LEADING = 'program-leading',       // i18n key: job_categories.program_leading
  SPORTS = 'sports',                         // i18n key: job_categories.sports
  ARTS = 'arts',                             // i18n key: job_categories.arts
  OTHER = 'other'                            // i18n key: job_categories.other
}

// i18n fordítások:
// hu/job_categories.json: { "camp_leadership": "Táborvezetés", "event_organization": "Rendezvényszervezés", "childcare": "Gyerekfelügyelet", "tutoring": "Korrepetálás", "translation": "Fordítás", "administration": "Adminisztráció", "program_leading": "Programvezetés", "sports": "Sport tevékenységek", "arts": "Művészeti programok", "other": "Egyéb" }
// en/job_categories.json: { "camp_leadership": "Camp Leadership", "event_organization": "Event Organization", "childcare": "Childcare", "tutoring": "Tutoring", "translation": "Translation", "administration": "Administration", "program_leading": "Program Leading", "sports": "Sports Activities", "arts": "Arts Programs", "other": "Other" }

enum JobType {
  OCCASIONAL = 'occasional',      // i18n key: job_types.occasional
  PERMANENT = 'permanent'         // i18n key: job_types.permanent
}

// i18n fordítások:
// hu/job_types.json: { "occasional": "Alkalmi munka", "permanent": "Állandó foglalkoztatás" }
// en/job_types.json: { "occasional": "Occasional Work", "permanent": "Permanent Employment" }

enum CompensationType {
  HOURLY = 'hourly',              // i18n key: compensation_types.hourly
  FIXED = 'fixed',                // i18n key: compensation_types.fixed
  DAILY = 'daily'                 // i18n key: compensation_types.daily
}

// i18n fordítások:
// hu/compensation_types.json: { "hourly": "Óradíj", "fixed": "Fix összeg", "daily": "Napi díj" }
// en/compensation_types.json: { "hourly": "Hourly Rate", "fixed": "Fixed Amount", "daily": "Daily Rate" }

enum JobVisibility {
  ACTIVE_ONLY = 'active-only',    // i18n key: job_visibility.active_only
  ALL_MADRICHIM = 'all-madrichim' // i18n key: job_visibility.all_madrichim
}

// i18n fordítások:
// hu/job_visibility.json: { "active_only": "Csak aktív madrihoknak", "all_madrichim": "Minden madrihnak" }
// en/job_visibility.json: { "active_only": "Active Madrichim Only", "all_madrichim": "All Madrichim" }

enum JobListingStatus {
  DRAFT = 'draft',                // i18n key: job_listing_status.draft
  PENDING = 'pending',            // i18n key: job_listing_status.pending
  ACTIVE = 'active',              // i18n key: job_listing_status.active
  CLOSED = 'closed',              // i18n key: job_listing_status.closed
  EXPIRED = 'expired',            // i18n key: job_listing_status.expired
  REJECTED = 'rejected'           // i18n key: job_listing_status.rejected
}

// i18n fordítások:
// hu/job_listing_status.json: { "draft": "Piszkozat", "pending": "Validálásra vár", "active": "Aktív", "closed": "Lezárt", "expired": "Lejárt", "rejected": "Elutasítva" }
// en/job_listing_status.json: { "draft": "Draft", "pending": "Pending", "active": "Active", "closed": "Closed", "expired": "Expired", "rejected": "Rejected" }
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
  SUBMITTED = 'submitted',        // i18n key: application_status.submitted
  VIEWED = 'viewed',              // i18n key: application_status.viewed
  SHORTLISTED = 'shortlisted',    // i18n key: application_status.shortlisted
  ACCEPTED = 'accepted',          // i18n key: application_status.accepted
  REJECTED = 'rejected'           // i18n key: application_status.rejected
}

// i18n fordítások:
// hu/application_status.json: { "submitted": "Elküldve", "viewed": "Megtekintve", "shortlisted": "Szűkített körben", "accepted": "Elfogadva", "rejected": "Elutasítva" }
// en/application_status.json: { "submitted": "Submitted", "viewed": "Viewed", "shortlisted": "Shortlisted", "accepted": "Accepted", "rejected": "Rejected" }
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
  EMPLOYER = 'employer',          // i18n key: rater_types.employer
  MADRIH = 'madrih'               // i18n key: rater_types.madrih
}

// i18n fordítások:
// hu/rater_types.json: { "employer": "Munkaadó", "madrih": "Madrih" }
// en/rater_types.json: { "employer": "Employer", "madrih": "Madrih" }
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

Minden védett endpoint a Strapi JWT tokent várja:
```
Authorization: Bearer <strapi_jwt_token>
```

**Token megszerzése:**
- Login endpoint: `POST /api/auth/local` → `{ jwt, user }`
- OAuth redirect: `/api/connect/google` → callback `?access_token=<jwt>`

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

## 4. Background Jobs

### 4.1 Scheduled Jobs (Cron)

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

## 11. Fejlesztési Feladatok

### 11.1 Seed Adatok Létrehozása

**Feladat:** Interaktív seeder script létrehozása minden előre definiált adathoz.

**Seeder létrehozás lépései:**

1. **Strapi Bootstrap Script** (`src/index.js` vagy külön seed script)
2. **Seed kérdések:** Fejlesztéskor prompt-okkal kérdezzük le az adatokat
3. **Seed kategóriák:**
   - MadrihSkill-ek (20-40 elem, slug + translationKey + order + icon)
   - CivilSkill-ek (széles lista, slug + translationKey)
   - TrainingPlace enum értékek
   - Teszt felhasználók (1 admin, 2 madrih, 2 employer, 1 dual role)
   - Teszt hirdetések (5-10 db különböző státuszokkal)
   - Teszt jelentkezések (különböző státuszokkal)

**Példa seeder struktúra:**
```typescript
// scripts/seed.ts
import inquirer from 'inquirer';

async function runSeeder() {
  const answers = await inquirer.prompt([
    {
      type: 'confirm',
      name: 'seedSkills',
      message: 'Seed MadrihSkill és CivilSkill adatok?',
      default: true
    },
    {
      type: 'confirm',
      name: 'seedUsers',
      message: 'Seed teszt felhasználók?',
      default: true
    },
    {
      type: 'number',
      name: 'jobListingCount',
      message: 'Hány teszt hirdetés?',
      default: 10
    }
  ]);
  
  if (answers.seedSkills) {
    await seedMadrihSkills();
    await seedCivilSkills();
  }
  
  if (answers.seedUsers) {
    await seedTestUsers();
  }
  
  // ...
}
```

**Seed adatok JSON fájlokban:**
- `seeds/madrih-skills.json`
- `seeds/civil-skills.json`
- `seeds/test-users.json`

---

### 11.2 Tesztelési Stratégia

**Feladat:** Átfogó tesztelési architektúra létrehozása.

#### Unit Tesztek (Backend - Strapi)
- **Eszköz:** Jest
- **Lefedettség:** Minimum 80%
- **Fókusz:**
  - Validációs szabályok (pl. `calculateAge()`, `calculateProfileCompleteness()`)
  - Lifecycle hooks (pl. `beforeCreate`, `afterCreate`)
  - Custom service-k (pl. `statusUpdateService`)
  - Utility függvények

**Példa teszt:**
```typescript
// tests/unit/madrih.test.ts
describe('Madrih Model', () => {
  test('calculateAge() returns correct age', () => {
    const birthDate = new Date('2000-05-15');
    const age = calculateAge(birthDate);
    expect(age).toBe(24); // 2025-ben
  });
  
  test('calculateProfileCompleteness() validates required fields', () => {
    const incompleteMadrih = { name: 'Test', dateOfBirth: null };
    expect(calculateProfileCompleteness(incompleteMadrih)).toBe(false);
  });
});
```

#### Integration Tesztek (Backend - Strapi API)
- **Eszköz:** Jest + Supertest
- **Fókusz:**
  - API endpoint-ok (CRUD műveletek)
  - Jogosultság ellenőrzés (role-based access)
  - Relációk helyes működése
  - JSON query paraméterek (JSON_CONTAINS)

**Példa teszt:**
```typescript
// tests/integration/job-listings.test.ts
describe('Job Listings API', () => {
  test('GET /api/job-listings filters by requiredSkills', async () => {
    const response = await request(strapi.server.httpServer)
      .get('/api/job-listings?filters[requiredSkills][$contains]=group-leadership')
      .set('Authorization', `Bearer ${testToken}`);
    
    expect(response.status).toBe(200);
    expect(response.body.data.length).toBeGreaterThan(0);
  });
});
```

#### E2E Tesztek (Frontend + Backend)
- **Eszköz:** Playwright vagy Cypress
- **Fókusz:**
  - User journey-k (regisztráció → profil kitöltése → jelentkezés)
  - Role váltás (dual user)
  - Hirdetés feladás és jóváhagyás
  - i18n működés (nyelvváltás)

**Példa teszt:**
```typescript
// tests/e2e/madrih-application.spec.ts
test('Madrih can apply to job listing', async ({ page }) => {
  await page.goto('/login');
  await login(page, 'madrih@test.com', 'password');
  
  await page.goto('/jobs');
  await page.click('text=Táborvezető');
  await page.click('button:has-text("Jelentkezem")');
  
  await page.fill('textarea[name="coverLetter"]', 'Test cover letter');
  await page.click('button:has-text("Küldés")');
  
  await expect(page.locator('text=Jelentkezés elküldve')).toBeVisible();
});
```

#### Teszt Környezetek
1. **Unit/Integration:** In-memory SQLite vagy MariaDB test container
2. **E2E:** Dedicated test database (MariaDB)
3. **CI/CD:** GitHub Actions minden PR-nél

**Teszt parancsok:**
```bash
npm run test:unit          # Unit tesztek
npm run test:integration   # Integration tesztek
npm run test:e2e          # E2E tesztek
npm run test:all          # Minden teszt
npm run test:coverage     # Coverage report
```

---

### 11.3 Lokális Fejlesztői Környezet

**Feladat:** Docker Compose alapú lokális környezet minden szolgáltatással.

#### Docker Compose Struktúra

**Fájl:** `docker-compose.yml`

```yaml
version: '3.8'

services:
  # MariaDB adatbázis
  db:
    image: mariadb:10.11
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: madrich_job_board
      MYSQL_USER: strapi
      MYSQL_PASSWORD: strapi
    ports:
      - "3306:3306"
    volumes:
      - db_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Strapi Backend
  backend:
    build: ./backend
    environment:
      DATABASE_CLIENT: mysql
      DATABASE_HOST: db
      DATABASE_PORT: 3306
      DATABASE_NAME: madrich_job_board
      DATABASE_USERNAME: strapi
      DATABASE_PASSWORD: strapi
      JWT_SECRET: your-jwt-secret
      ADMIN_JWT_SECRET: your-admin-jwt-secret
      APP_KEYS: key1,key2,key3,key4
      API_TOKEN_SALT: your-api-token-salt
      TRANSFER_TOKEN_SALT: your-transfer-token-salt
      # OAuth Providers
      GOOGLE_CLIENT_ID: ${GOOGLE_CLIENT_ID}
      GOOGLE_CLIENT_SECRET: ${GOOGLE_CLIENT_SECRET}
      FACEBOOK_APP_ID: ${FACEBOOK_APP_ID}
      FACEBOOK_APP_SECRET: ${FACEBOOK_APP_SECRET}
      # Storage
      CLOUDINARY_NAME: ${CLOUDINARY_NAME}
      CLOUDINARY_KEY: ${CLOUDINARY_KEY}
      CLOUDINARY_SECRET: ${CLOUDINARY_SECRET}
      # Email
      RESEND_API_KEY: ${RESEND_API_KEY}
    ports:
      - "1337:1337"
    volumes:
      - ./backend:/app
      - /app/node_modules
    depends_on:
      db:
        condition: service_healthy
    command: npm run develop

  # React + Vite Frontend
  frontend:
    build: ./frontend
    environment:
      VITE_API_URL: http://localhost:1337/api
    ports:
      - "3000:3000"
    volumes:
      - ./frontend:/app
      - /app/node_modules
      - /app/dist
    depends_on:
      - backend
    command: npm run dev

  # Maildev (email tesztelés)
  maildev:
    image: maildev/maildev
    ports:
      - "1080:1080"  # Web UI
      - "1025:1025"  # SMTP

volumes:
  db_data:
```

#### Környezeti Változók

**Fájl:** `.env.local`
```env
# Database
DATABASE_CLIENT=mysql
DATABASE_HOST=localhost
DATABASE_PORT=3306
DATABASE_NAME=madrich_job_board
DATABASE_USERNAME=strapi
DATABASE_PASSWORD=strapi

# Strapi Secrets
JWT_SECRET=your-jwt-secret
ADMIN_JWT_SECRET=your-admin-jwt-secret
APP_KEYS=key1,key2,key3,key4
API_TOKEN_SALT=your-api-token-salt
TRANSFER_TOKEN_SALT=your-transfer-token-salt

# OAuth Providers
GOOGLE_CLIENT_ID=your-google-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=GOCSPX-...
FACEBOOK_APP_ID=123456789012345
FACEBOOK_APP_SECRET=abcdef0123456789...

# Cloudinary
CLOUDINARY_NAME=your_cloud_name
CLOUDINARY_KEY=your_api_key
CLOUDINARY_SECRET=your_api_secret

# Resend
RESEND_API_KEY=re_...

# Frontend
VITE_API_URL=http://localhost:1337/api
```

#### Lokális Futtatás

**Telepítés:**
```bash
# 1. Repository klónozása
git clone https://github.com/org/madrich-job-board.git
cd madrich-job-board

# 2. Környezeti változók
cp .env.example .env.local
# Szerkeszd a .env.local fájlt

# 3. Docker szolgáltatások indítása
docker-compose up -d

# 4. Várj míg a szolgáltatások elindulnak
docker-compose logs -f backend
# Ctrl+C ha látod: "Server started"

# 5. Seed adatok betöltése
docker-compose exec backend npm run seed

# 6. Alkalmazás elérése
# Backend: http://localhost:1337/admin
# Frontend: http://localhost:3000
# Maildev: http://localhost:1080
```

**Hasznos parancsok:**
```bash
# Logok megtekintése
docker-compose logs -f [service_name]

# Szolgáltatás újraindítása
docker-compose restart [service_name]

# Tisztítás (adatbázis törlése)
docker-compose down -v

# Tesztek futtatása
docker-compose exec backend npm run test
docker-compose exec frontend npm run test
```

#### Fejlesztői Workflow

1. **Első indítás:** `docker-compose up -d` → seed script → tesztelés
2. **Kód módosítás:** Hot reload automatikus (backend + frontend)
3. **Adatbázis séma változás:** Strapi auto-migration vagy manuális migrate
4. **Teszt futtatás:** `docker-compose exec backend npm run test`
5. **Cleanup:** `docker-compose down -v` ha tiszta indítás kell

---

**Dokumentum vége**
