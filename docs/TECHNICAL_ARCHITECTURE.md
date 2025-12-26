# Technical Architecture Document
## Madrih Job Board Platform

**Verzió:** 1.5  
**Dátum:** 2025-12-25  
**Státusz:** Draft

---

## 1. Architektúra áttekintés

### 1.1 Rendszer komponensek

```
┌─────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                         │
├─────────────────────────────────────────────────────────────┤
│  React Frontend (Vite)                                       │
│  - React Router                                              │
│  - TanStack Query (React Query)                              │
│  - Zustand (state management)                                │
│  - Tailwind CSS + shadcn/ui                                  │
└────────────────────┬────────────────────────────────────────┘
                     │
                     │ HTTPS / REST API
                     │
┌────────────────────▼────────────────────────────────────────┐
│                    AUTHENTICATION LAYER                      │
├─────────────────────────────────────────────────────────────┤
│  Strapi Users & Permissions Plugin                           │
│  - User Management                                           │
│  - OAuth (Google, Facebook, Email)                           │
│  - JWT Token Management                                      │
│  - Role-Based Access Control                                 │
└────────────────────┬────────────────────────────────────────┘
                     │
                     │ JWT Validation
                     │
┌────────────────────▼────────────────────────────────────────┐
│                      BACKEND LAYER                           │
├─────────────────────────────────────────────────────────────┤
│  Strapi CMS (Node.js)                                        │
│  - Content Types (Models)                                    │
│  - REST API + GraphQL (optional)                             │
│  - Custom Controllers & Services                             │
│  - Plugin System                                             │
│  - Admin Panel                                               │
└────────────────────┬────────────────────────────────────────┘
                     │
                     │ ORM (Strapi Entity Service)
                     │
┌────────────────────▼────────────────────────────────────────┐
│                      DATABASE LAYER                          │
├─────────────────────────────────────────────────────────────┤
│  Azure Database for MariaDB (Burstable B1ms)                │
│  - MariaDB 10.11+ (JSON support 10.2+)                       │
│  - User profiles, Job listings, Applications                │
│  - Ratings & Reviews, Skills (JSON array storage)           │
│  - Automated backups, High availability option              │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                     EXTERNAL SERVICES                        │
├─────────────────────────────────────────────────────────────┤
│  - Cloudflare Images (képfeltöltés - 100k kép/hó ingyenes)  │
│  - Azure Communication Services (email - 500 email/hó free) │
│  - Cloudflare Pages (frontend hosting - ingyenes)           │
│  - Azure App Service (backend - Free/B1 tier, 2000 USD)    │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Frontend architektúra

### 2.1 Technology Stack

**Core:**
- **React 18+** - UI library
- **Vite** - Build tool és dev server
- **TypeScript** - Type safety

**Routing:**
- **React Router v6** - Client-side routing

**State Management:**
- **Zustand** - Globális state (user preferences, UI state)
- **TanStack Query (React Query)** - Server state management, caching

**UI Framework:**
- **Tailwind CSS** - Utility-first CSS
- **shadcn/ui** - Komponens library (Radix UI primitives)
- **Lucide React** - Ikonok

**Forms:**
- **React Hook Form** - Form handling
- **Zod** - Schema validation

**HTTP Client:**
- **Axios** - API kommunikáció (JWT token auth headers)

**Date Handling:**
- **date-fns** - Dátum manipuláció és formázás

**File Upload:**
- **react-dropzone** - Drag & drop fájl feltöltés

**Internationalization (i18n - v1.5 Full Support):**
- **react-i18next** - Többnyelvű támogatás (korlátlan számú nyelv)
- **i18next** - Core i18n framework
- **i18next-browser-languagedetector** - Nyelvfelismerés
- **MVP nyelvek:** Magyar (hu), Angol (en)
- **Bővíthetőség:** Admin bármikor hozzáadhat új nyelveket az admin felületen
- **Best practices:**
  - Kulcs alapú fordítás: `"profile.title": "Profil"`
  - Dátum/idő/szám formázás locale szerint (Intl API)
  - Pluralizáció támogatása (i18next plural rules)
  - Fallback angol nyelvre, ha fordítás hiányzik
  - RTL nyelvek előkészítése (jövőbeli fázis)

### 2.2 Projekt struktúra

```
src/
├── assets/              # Statikus fájlok (képek, fontok)
├── components/          # Újrafelhasználható komponensek
│   ├── ui/             # shadcn/ui komponensek
│   ├── layout/         # Layout komponensek (Header, Footer, Sidebar)
│   ├── forms/          # Form komponensek
│   └── shared/         # Közös komponensek (Loading, ErrorBoundary)
├── features/           # Feature-based modulok
│   ├── auth/           # Auth related
│   │   ├── components/
│   │   ├── hooks/
│   │   └── utils/
│   ├── madrih/         # Madrih profile management
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   └── types/
│   ├── jobs/           # Job listings és applications
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   └── types/
│   ├── employer/       # Employer dashboard
│   └── admin/          # Admin panel
├── hooks/              # Közös custom hooks
├── i18n/               # Nyelvi fájlok
│   ├── locales/
│   │   ├── hu/         # Magyar fordítások
│   │   │   ├── common.json
│   │   │   ├── auth.json
│   │   │   ├── jobs.json
│   │   │   └── profile.json
│   │   ├── en/         # Angol fordítások
│   │   │   ├── common.json
│   │   │   ├── auth.json
│   │   │   ├── jobs.json
│   │   │   └── profile.json
│   │   └── {lang}/    # Egyéb nyelvek (de, fr, he, stb.)
│   │       ├── common.json
│   │       ├── auth.json
│   │       ├── jobs.json
│   │       └── profile.json
│   └── config.ts       # i18n konfiguráció (összes aktív nyelv)
├── lib/                # Utility functions, API client setup
├── pages/              # Page komponensek (route-hoz)
├── routes/             # Routing konfiguráció
├── stores/             # Zustand store-ok
├── types/              # TypeScript type definitions
├── styles/             # Globális CSS fájlok
├── App.tsx
└── main.tsx
```

**Nyelvi fájlok struktúra (v1.5 - Unlimited Languages):**
- Minden szöveg külön JSON fájlokban, feature szerint csoportosítva
- MVP nyelvek: Magyar (hu) és Angol (en)
- Admin új nyelveket adhat hozzá az admin felületen:
  - Nyelv kód megadása (pl. "de", "fr", "he")
  - Nyelv név megadása (pl. "Deutsch", "Français", "עברית")
  - Nyelvi fájlok feltöltése/szerkesztése
  - Aktív/Inaktív státusz (csak aktív nyelvek jelennek meg)
- Szakmai fordítás szükséges minden új nyelvhez
- Nyelvváltás a felhasználói beállításokban és a headerben (zászló ikonok vagy nyelv nevek)
- localStorage tárolás: felhasználó választása megmarad
- Böngésző nyelve alapértelmezésként az első látogatáskor
│   │   └── types/
│   ├── jobs/           # Job listings és applications
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   └── types/
│   ├── employer/       # Employer dashboard
│   └── admin/          # Admin panel
├── hooks/              # Közös custom hooks
├── lib/                # Utility functions, API client setup
├── pages/              # Page komponensek (route-hoz)
├── routes/             # Routing konfiguráció
├── stores/             # Zustand store-ok
├── types/              # TypeScript type definitions
├── styles/             # Globális CSS fájlok
├── App.tsx
└── main.tsx
```

### 2.3 Routing struktúra (v1.5 - Dual Role support)

```typescript
// Public routes
/                           // Landing page
/login                      // Login page (Strapi auth)
/register                   // Register page (Strapi auth)
/jobs                       // Public job listings
/jobs/:id                   // Job detail page
/madrichim                  // Madrih gallery (public)
/madrichim/:id              // Madrih profile (public view)

// Protected routes - Madrih (role: 'madrih')
/dashboard                  // Madrih dashboard
/profile                    // Own profile edit
/profile/onboarding         // Multi-step onboarding
/applications               // My applications
/applications/:id           // Application detail

// Protected routes - Employer (role: 'employer')
/employer/dashboard         // Employer dashboard
/employer/profile           // Employer profile edit
/employer/jobs              // My job listings
/employer/jobs/new          // Create job listing
/employer/jobs/:id          // Job detail with applicants
/employer/jobs/:id/edit     // Edit job listing
/employer/jobs/:id/reactivate // Reactivate expired job (v1.5)

// Dual Role - Role Switcher (v1.5)
// Felhasználó létrehozhat madrih ÉS employer profilt is (opcionális)
// Header-ben szerepváltás a két nézet között (localStorage: currentView)
// Navigation és dashboard dinamikusan változik a currentView alapján
// Ha csak egy profil létezik, nincs szerepváltó gomb

// Protected routes - Admin (role: 'admin')
/admin                      // Admin dashboard
/admin/madrichim            // Madrih management
/admin/madrichim/:id        // Madrih validation
/admin/jobs                 // Job listing management
/admin/jobs/:id             // Job validation
/admin/users                // User management
/admin/reports              // Analytics & reports
/admin/config               // Platform configuration (v1.5)
/admin/config/categories    // Admin-editable categories (v1.5)
/admin/config/languages     // Language management (v1.5)

// Legal
/terms                      // Terms of Service
/privacy                    // Privacy Policy
```

**Dual Role Navigation Pattern:**
```typescript
// Header component
const Header = () => {
  const { user } = useAuth();
  const [currentView, setCurrentView] = useLocalStorage<'madrih' | 'employer'>('currentView', 'madrih');
  
  // Ellenőrzés: van-e mindkét profil?
  const hasMadrihProfile = user.madrihProfile !== null;
  const hasEmployerProfile = user.employerProfile !== null;
  const canSwitchView = hasMadrihProfile && hasEmployerProfile;
  
  const switchView = (newView: 'madrih' | 'employer') => {
    setCurrentView(newView);
    navigate(newView === 'madrih' ? '/dashboard' : '/employer/dashboard');
  };
  
  return (
    <header>
      {canSwitchView && (
        <ViewSwitcher activeView={currentView} onSwitch={switchView} />
      )}
      {/* Navigation menü currentView alapján */}
      {currentView === 'madrih' ? <MadrihNav /> : <EmployerNav />}
    </header>
  );
};

// Strapi permission check (backend middleware)
module.exports = async (ctx, next) => {
  const user = ctx.state.user;
  
  // Admin check
  if (ctx.request.path.startsWith('/api/admin/')) {
    if (user.role.type !== 'admin') {
      return ctx.forbidden('Admin jogosultság szükséges');
    }
  }
  
  // Madrih profile check
  if (ctx.request.path.startsWith('/api/madrichim/me')) {
    if (!user.madrihProfile) {
      return ctx.forbidden('Madrih profil szükséges');
    }
  }
  
  // Employer profile check
  if (ctx.request.path.startsWith('/api/employers/me')) {
    if (!user.employerProfile) {
      return ctx.forbidden('Munkaadói profil szükséges');
    }
  }
  
  await next();
};
```


### 2.4 State Management stratégia

**Zustand (Global UI State):**
```typescript
// stores/authStore.ts
interface AuthState {
  user: User | null;
  isAuthenticated: boolean;
  role: 'madrih' | 'employer' | 'admin' | null;
}

// stores/uiStore.ts
interface UIState {
  sidebarOpen: boolean;
  theme: 'light' | 'dark';
  notifications: Notification[];
}
```

**TanStack Query (Server State):**
```typescript
// features/jobs/hooks/useJobs.ts
export const useJobs = (filters: JobFilters) => {
  return useQuery({
    queryKey: ['jobs', filters],
    queryFn: () => jobService.getJobs(filters),
    staleTime: 5 * 60 * 1000, // 5 minutes
  });
};

// features/jobs/hooks/useCreateJob.ts
export const useCreateJob = () => {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: jobService.createJob,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['jobs'] });
    },
  });
};
```

### 2.5 Authentication Flow (Strapi Users & Permissions)

```typescript
// lib/api/auth.ts
import axios from 'axios';

const API_URL = import.meta.env.VITE_API_URL;

export const authAPI = {
  // Email/password login
  async login(email: string, password: string) {
    const response = await axios.post(`${API_URL}/api/auth/local`, {
      identifier: email,
      password
    });
    return response.data; // { jwt, user }
  },

  // Register
  async register(email: string, password: string, username: string) {
    const response = await axios.post(`${API_URL}/api/auth/local/register`, {
      email,
      password,
      username
    });
    return response.data; // { jwt, user }
  },

  // OAuth Google redirect
  getGoogleAuthURL() {
    return `${API_URL}/api/connect/google`;
  },

  // OAuth Facebook redirect
  getFacebookAuthURL() {
    return `${API_URL}/api/connect/facebook`;
  },

  // Forgot password
  async forgotPassword(email: string) {
    const response = await axios.post(`${API_URL}/api/auth/forgot-password`, { email });
    return response.data;
  },

  // Reset password
  async resetPassword(code: string, password: string, passwordConfirmation: string) {
    const response = await axios.post(`${API_URL}/api/auth/reset-password`, {
      code,
      password,
      passwordConfirmation
    });
    return response.data;
  }
};

// routes/ProtectedRoute.tsx
import { Navigate } from 'react-router-dom';
import { useAuth } from '@/lib/hooks/useAuth';

export const ProtectedRoute = ({ 
  children, 
  requiredRole 
}: { 
  children: React.ReactNode;
  requiredRole?: string;
}) => {
  const { user, isLoading } = useAuth();
  
  if (isLoading) return <LoadingSpinner />;
  if (!user) return <Navigate to="/login" />;
  
  // Check role from Strapi user.role
  if (requiredRole && user.role.type !== requiredRole) {
    return <Navigate to="/unauthorized" />;
  }
  
  return <>{children}</>;
};
```

### 2.6 API Client setup

```typescript
// lib/apiClient.ts
import axios from 'axios';

const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Request interceptor - add JWT token from localStorage
apiClient.interceptors.request.use((config) => {
  const token = localStorage.getItem('jwt');
  
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  
  return config;
});

// Response interceptor - error handling
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      // Unauthorized - redirect to login
      localStorage.removeItem('jwt');
      localStorage.removeItem('user');
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

export default apiClient;
    if (error.response?.status === 401) {
      // Redirect to login
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

export default apiClient;
```

---

## 3. Backend architektúra (Strapi)

### 3.1 Technology Stack

**Core:**
- **Strapi v4** - Headless CMS
- **Node.js 18+** - Runtime
- **TypeScript** - Type safety

**Database:**
- **MariaDB 10.11+** - Production database (JSON support 10.2+)
- **SQLite** - Development (opcionális)

**Authentication:**
- **Strapi Users & Permissions Plugin** - Native JWT auth, OAuth providers

**File Storage:**
- **Cloudflare Images** - Képfeltöltés és tárolás (100k kép/hó ingyenes)
- **Alternatíva:** Azure Blob Storage

**Email:**
- **Strapi Email Plugin** - Email notifications
- **Azure Communication Services** - Email provider (500 email/hó ingyenes)
- **Alternatíva:** SendGrid (Azure Marketplace, 25k/hó ingyenes)

### 3.2 Strapi projekt struktúra

```
backend/
├── config/
│   ├── admin.ts            # Admin panel config
│   ├── api.ts              # API config
│   ├── database.ts         # Database connection
│   ├── middlewares.ts      # Global middlewares
│   ├── plugins.ts          # Plugin configuration
│   └── server.ts           # Server config
├── src/
│   ├── api/                # Content types & APIs
│   │   ├── madrih/
│   │   │   ├── content-types/
│   │   │   │   └── madrih/
│   │   │   │       └── schema.json
│   │   │   ├── controllers/
│   │   │   │   └── madrih.ts
│   │   │   ├── routes/
│   │   │   │   └── madrih.ts
│   │   │   └── services/
│   │   │       └── madrih.ts
│   │   ├── job-listing/
│   │   ├── application/
│   │   ├── rating/
│   │   ├── employer/
│   │   └── ...
│   ├── extensions/         # Core extensions
│   │   └── users-permissions/  # OAuth config, custom auth logic
│   ├── middlewares/        # Custom middlewares
│   │   ├── rate-limit.ts
│   │   └── error-handler.ts
│   ├── plugins/            # Custom plugins
│   └── index.ts
├── types/                  # TypeScript types
├── .env
└── package.json
```

### 3.3 Content Types (Models)

#### 3.3.1 User (Strapi Users & Permissions)
```json
{
  "kind": "collectionType",
  "collectionName": "users",
  "info": {
    "singularName": "user",
    "pluralName": "users",
    "displayName": "User"
  },
  "attributes": {
    "username": {
      "type": "string",
      "unique": true,
      "required": true
    },
    "email": {
      "type": "email",
      "unique": true,
      "required": true
    },
    "password": {
      "type": "password",
      "required": true
    },
    "role": {
      "type": "relation",
      "relation": "manyToOne",
      "target": "plugin::users-permissions.role"
    },
    "madrihProfile": {
      "type": "relation",
      "relation": "oneToOne",
      "target": "api::madrih.madrih"
    },
    "employerProfile": {
      "type": "relation",
      "relation": "oneToOne",
      "target": "api::employer.employer"
    }
  }
}
```

#### 3.3.2 Madrih Profile
```json
{
  "kind": "collectionType",
  "collectionName": "madrichim",
  "info": {
    "singularName": "madrih",
    "pluralName": "madrichim",
    "displayName": "Madrih"
  },
  "attributes": {
    "user": {
      "type": "relation",
      "relation": "oneToOne",
      "target": "plugin::users-permissions.user"
    },
    "firstName": {
      "type": "string",
      "required": true
    },
    "lastName": {
      "type": "string",
      "required": true
    },
    "phoneNumber": {
      "type": "string"
    },
    "profilePicture": {
      "type": "media",
      "multiple": false,
      "allowedTypes": ["images"]
    },
    "bio": {
      "type": "text",
      "maxLength": 500
    },
    "status": {
      "type": "enumeration",
      "enum": ["not-madrih", "trainee", "active", "veteran-temp", "veteran"],
      "default": "not-madrih"
    },
    "trainingYear": {
      "type": "integer"
    },
    "trainingPlace": {
      "type": "enumeration",
      "enum": ["szarvas", "somer", "hanoar", "sahar", "other"]
    },
    "activeYears": {
      "type": "component",
      "repeatable": true,
      "component": "madrih.active-year"
    },
    "strengths": {
      "type": "relation",
      "relation": "manyToMany",
      "target": "api::skill.skill"
    },
    "civilSkills": {
      "type": "json"
    },
    "languages": {
      "type": "component",
      "repeatable": true,
      "component": "madrih.language"
    },
    "isProfileComplete": {
      "type": "boolean",
      "default": false
    },
    "isValidated": {
      "type": "boolean",
      "default": false
    },
    "validatedBy": {
      "type": "relation",
      "relation": "manyToOne",
      "target": "plugin::users-permissions.user"
    },
    "validatedAt": {
      "type": "datetime"
    },
    "applications": {
      "type": "relation",
      "relation": "oneToMany",
      "target": "api::application.application",
      "mappedBy": "madrih"
    },
    "ratings": {
      "type": "relation",
      "relation": "oneToMany",
      "target": "api::rating.rating",
      "mappedBy": "madrih"
    },
    "averageRating": {
      "type": "decimal",
      "default": 0
    }
  }
}
```

**Components:**

**madrih.active-year:**
```json
{
  "collectionName": "components_madrih_active_years",
  "info": {
    "displayName": "Active Year",
    "description": "Period of active volunteering"
  },
  "attributes": {
    "organization": {
      "type": "string",
      "required": true
    },
    "startDate": {
      "type": "date",
      "required": true
    },
    "endDate": {
      "type": "date"
    },
    "isCurrent": {
      "type": "boolean",
      "default": false
    }
  }
}
```

**madrih.language:**
```json
{
  "collectionName": "components_madrih_languages",
  "info": {
    "displayName": "Language",
    "description": "Language proficiency"
  },
  "attributes": {
    "language": {
      "type": "string",
      "required": true
    },
    "level": {
      "type": "enumeration",
      "enum": ["A1", "A2", "B1", "B2", "C1", "C2"],
      "required": true
    }
  }
}
```

#### 3.3.3 Skill (Reference data)
```json
{
  "kind": "collectionType",
  "collectionName": "skills",
  "info": {
    "singularName": "skill",
    "pluralName": "skills",
    "displayName": "Skill"
  },
  "attributes": {
    "name": {
      "type": "string",
      "required": true,
      "unique": true
    },
    "nameEn": {
      "type": "string"
    },
    "category": {
      "type": "enumeration",
      "enum": ["leadership", "programming", "sports", "arts", "other"]
    },
    "madrichim": {
      "type": "relation",
      "relation": "manyToMany",
      "target": "api::madrih.madrih",
      "mappedBy": "strengths"
    }
  }
}
```

#### 3.3.4 Job Listing
```json
{
  "kind": "collectionType",
  "collectionName": "job_listings",
  "info": {
    "singularName": "job-listing",
    "pluralName": "job-listings",
    "displayName": "Job Listing"
  },
  "attributes": {
    "employer": {
      "type": "relation",
      "relation": "manyToOne",
      "target": "api::employer.employer",
      "inversedBy": "jobListings"
    },
    "title": {
      "type": "string",
      "required": true
    },
    "description": {
      "type": "richtext",
      "required": true
    },
    "category": {
      "type": "enumeration",
      "enum": [
        "camp-leadership",
        "event-organization",
        "childcare",
        "tutoring",
        "translation",
        "administration",
        "program-leading",
        "other"
      ],
      "required": true
    },
    "jobType": {
      "type": "enumeration",
      "enum": ["one-time", "recurring", "project"],
      "required": true
    },
    "startDate": {
      "type": "date"
    },
    "endDate": {
      "type": "date"
    },
    "duration": {
      "type": "string"
    },
    "isFlexible": {
      "type": "boolean",
      "default": false
    },
    "compensationType": {
      "type": "enumeration",
      "enum": ["hourly", "fixed", "daily"],
      "required": true
    },
    "compensationAmount": {
      "type": "integer",
      "required": true
    },
    "currency": {
      "type": "string",
      "default": "HUF"
    },
    "paymentMethod": {
      "type": "string"
    },
    "requiredSkills": {
      "type": "relation",
      "relation": "manyToMany",
      "target": "api::skill.skill"
    },
    "requiredLanguages": {
      "type": "json"
    },
    "minimumExperience": {
      "type": "string"
    },
    "otherRequirements": {
      "type": "text"
    },
    "visibility": {
      "type": "enumeration",
      "enum": ["active-only", "all-madrichim"],
      "default": "active-only"
    },
    "contactName": {
      "type": "string",
      "required": true
    },
    "contactEmail": {
      "type": "email",
      "required": true
    },
    "contactPhone": {
      "type": "string"
    },
    "location": {
      "type": "string"
    },
    "isValidated": {
      "type": "boolean",
      "default": false
    },
    "validatedBy": {
      "type": "relation",
      "relation": "manyToOne",
      "target": "plugin::users-permissions.user"
    },
    "validatedAt": {
      "type": "datetime"
    },
    "status": {
      "type": "enumeration",
      "enum": ["draft", "pending", "active", "closed", "rejected"],
      "default": "pending"
    },
    "applications": {
      "type": "relation",
      "relation": "oneToMany",
      "target": "api::application.application",
      "mappedBy": "jobListing"
    },
    "expiresAt": {
      "type": "datetime"
    }
  }
}
```

#### 3.3.5 Application
```json
{
  "kind": "collectionType",
  "collectionName": "applications",
  "info": {
    "singularName": "application",
    "pluralName": "applications",
    "displayName": "Application"
  },
  "attributes": {
    "madrih": {
      "type": "relation",
      "relation": "manyToOne",
      "target": "api::madrih.madrih",
      "inversedBy": "applications"
    },
    "jobListing": {
      "type": "relation",
      "relation": "manyToOne",
      "target": "api::job-listing.job-listing",
      "inversedBy": "applications"
    },
    "coverLetter": {
      "type": "text"
    },
    "status": {
      "type": "enumeration",
      "enum": ["submitted", "viewed", "shortlisted", "accepted", "rejected"],
      "default": "submitted"
    },
    "appliedAt": {
      "type": "datetime",
      "default": "now"
    },
    "viewedAt": {
      "type": "datetime"
    },
    "respondedAt": {
      "type": "datetime"
    }
  }
}
```

#### 3.3.6 Employer
```json
{
  "kind": "collectionType",
  "collectionName": "employers",
  "info": {
    "singularName": "employer",
    "pluralName": "employers",
    "displayName": "Employer"
  },
  "attributes": {
    "user": {
      "type": "relation",
      "relation": "oneToOne",
      "target": "plugin::users-permissions.user"
    },
    "companyName": {
      "type": "string"
    },
    "contactPerson": {
      "type": "string",
      "required": true
    },
    "phoneNumber": {
      "type": "string"
    },
    "type": {
      "type": "enumeration",
      "enum": ["individual", "organization", "business"],
      "default": "individual"
    },
    "description": {
      "type": "text"
    },
    "website": {
      "type": "string"
    },
    "jobListings": {
      "type": "relation",
      "relation": "oneToMany",
      "target": "api::job-listing.job-listing",
      "mappedBy": "employer"
    },
    "ratingsGiven": {
      "type": "relation",
      "relation": "oneToMany",
      "target": "api::rating.rating",
      "mappedBy": "employer"
    }
  }
}
```

#### 3.3.7 Rating
```json
{
  "kind": "collectionType",
  "collectionName": "ratings",
  "info": {
    "singularName": "rating",
    "pluralName": "ratings",
    "displayName": "Rating"
  },
  "attributes": {
    "madrih": {
      "type": "relation",
      "relation": "manyToOne",
      "target": "api::madrih.madrih",
      "inversedBy": "ratings"
    },
    "employer": {
      "type": "relation",
      "relation": "manyToOne",
      "target": "api::employer.employer",
      "inversedBy": "ratingsGiven"
    },
    "jobListing": {
      "type": "relation",
      "relation": "manyToOne",
      "target": "api::job-listing.job-listing"
    },
    "rating": {
      "type": "integer",
      "min": 1,
      "max": 5,
      "required": true
    },
    "review": {
      "type": "text"
    },
    "wouldRecommend": {
      "type": "boolean"
    },
    "createdAt": {
      "type": "datetime"
    }
  }
}
```

### 3.4 Custom Middlewares

#### 3.4.1 Rate Limiting Middleware

```typescript
// src/middlewares/rate-limit.ts
import rateLimit from 'koa-ratelimit';
import Redis from 'ioredis';

const redis = new Redis({
  host: process.env.REDIS_HOST || 'localhost',
  port: parseInt(process.env.REDIS_PORT || '6379'),
});

export default (config) => {
  return rateLimit({
    driver: 'redis',
    db: redis,
    duration: 60000, // 1 minute
    max: config.max || 100, // max requests per duration
    id: (ctx) => ctx.ip,
    headers: {
      remaining: 'X-RateLimit-Remaining',
      reset: 'X-RateLimit-Reset',
      total: 'X-RateLimit-Total',
    },
    errorMessage: 'Rate limit exceeded. Please try again later.',
  });
};
```

#### 3.4.2 Error Handler Middleware

```typescript
// src/middlewares/error-handler.ts
export default (config, { strapi }) => {
  return async (ctx, next) => {
    try {
      await next();
    } catch (error) {
      const status = error.status || 500;
      const message = error.message || 'Internal Server Error';

      // Log error
      strapi.log.error(error);

      // Don't expose stack trace in production
      const response = {
        error: {
          status,
          message,
          ...(process.env.NODE_ENV === 'development' && { stack: error.stack }),
        },
      };

      ctx.status = status;
      ctx.body = response;
    }
  };
};
    }

    // Role check (Strapi Users & Permissions plugin szerepkör)
    if (requiredRole) {
      const userRoleType = user.role.type;
      
      // Dual role mindig hozzáfér madrih és employer funkciókhoz
      if (requiredRole === 'madrih' && userRoleType !== 'madrih' && userRoleType !== 'dual') {
        return ctx.forbidden('Madrih vagy Dual szerepkör szükséges');
      }
      if (requiredRole === 'employer' && userRoleType !== 'employer' && userRoleType !== 'dual') {
        return ctx.forbidden('Employer vagy Dual szerepkör szükséges');
      }
      if (requiredRole === 'admin' && userRoleType !== 'admin') {
        return ctx.forbidden('Admin szerepkör szükséges');
      }
    }

    await next();
  };
};
```

#### 3.4.3 Bootstrap Script - Szerepkörök és Jogosultságok

```typescript
// src/bootstrap/roles.ts
import { Strapi } from '@strapi/strapi';

interface RolePermission {
  action: string;
  subject: string;
  fields?: string[];
  conditions?: any[];
}

export async function seedRoles(strapi: Strapi) {
  const roleService = strapi.service('plugin::users-permissions.role');
  
  // 1. Madrih szerepkör
  let madrihRole = await strapi.query('plugin::users-permissions.role').findOne({
    where: { type: 'madrih' }
  });
  
  if (!madrihRole) {
    madrihRole = await strapi.query('plugin::users-permissions.role').create({
      data: {
        name: 'Madrih',
        description: 'Madrich felhasználói szerepkör - álláskeresés, profilkezelés, jelentkezések',
        type: 'madrih'
      }
    });
    
    // Madrih jogosultságok
    const madrihPermissions: RolePermission[] = [
      // Saját profil
      { action: 'find', subject: 'api::madrih.madrih' },
      { action: 'findOne', subject: 'api::madrih.madrih' },
      { action: 'update', subject: 'api::madrih.madrih', conditions: [{ 'user.id': '$user.id' }] },
      // Állások böngészése
      { action: 'find', subject: 'api::job-listing.job-listing' },
      { action: 'findOne', subject: 'api::job-listing.job-listing' },
      // Jelentkezések
      { action: 'create', subject: 'api::application.application' },
      { action: 'find', subject: 'api::application.application', conditions: [{ 'madrih.user.id': '$user.id' }] },
      { action: 'findOne', subject: 'api::application.application', conditions: [{ 'madrih.user.id': '$user.id' }] },
      { action: 'update', subject: 'api::application.application', conditions: [{ 'madrih.user.id': '$user.id' }] },
      { action: 'delete', subject: 'api::application.application', conditions: [{ 'madrih.user.id': '$user.id' }] },
      // Értékelések (munkaadók értékelése)
      { action: 'find', subject: 'api::rating.rating' },
      { action: 'findOne', subject: 'api::rating.rating' },
      { action: 'create', subject: 'api::rating.rating' },
      // Skill-ek
      { action: 'find', subject: 'api::skill.skill' },
      { action: 'findOne', subject: 'api::skill.skill' },
      // Konfiguráció
      { action: 'find', subject: 'api::configuration.configuration' },
      { action: 'findOne', subject: 'api::configuration.configuration' }
    ];
    
    await assignPermissionsToRole(strapi, madrihRole.id, madrihPermissions);
  }
  
  // 2. Employer szerepkör
  let employerRole = await strapi.query('plugin::users-permissions.role').findOne({
    where: { type: 'employer' }
  });
  
  if (!employerRole) {
    employerRole = await strapi.query('plugin::users-permissions.role').create({
      data: {
        name: 'Employer',
        description: 'Munkaadói szerepkör - hirdetések kezelése, jelentkezések kezelése',
        type: 'employer'
      }
    });
    
    // Employer jogosultságok
    const employerPermissions: RolePermission[] = [
      // Saját employer profil
      { action: 'find', subject: 'api::employer.employer' },
      { action: 'findOne', subject: 'api::employer.employer' },
      { action: 'update', subject: 'api::employer.employer', conditions: [{ 'user.id': '$user.id' }] },
      // Hirdetések (saját)
      { action: 'create', subject: 'api::job-listing.job-listing' },
      { action: 'find', subject: 'api::job-listing.job-listing', conditions: [{ 'employer.user.id': '$user.id' }] },
      { action: 'findOne', subject: 'api::job-listing.job-listing', conditions: [{ 'employer.user.id': '$user.id' }] },
      { action: 'update', subject: 'api::job-listing.job-listing', conditions: [{ 'employer.user.id': '$user.id' }] },
      { action: 'delete', subject: 'api::job-listing.job-listing', conditions: [{ 'employer.user.id': '$user.id' }] },
      // Jelentkezések (saját hirdetésekhez)
      { action: 'find', subject: 'api::application.application' },
      { action: 'findOne', subject: 'api::application.application' },
      { action: 'update', subject: 'api::application.application', fields: ['status', 'employerNotes'] },
      // Értékelések (madrichim értékelése)
      { action: 'find', subject: 'api::rating.rating' },
      { action: 'findOne', subject: 'api::rating.rating' },
      { action: 'create', subject: 'api::rating.rating' },
      // Madrichim böngészése (csak publikus mezők)
      { action: 'find', subject: 'api::madrih.madrih', fields: ['firstName', 'lastName', 'bio', 'strengths', 'status', 'activeYears'] },
      { action: 'findOne', subject: 'api::madrih.madrih', fields: ['firstName', 'lastName', 'bio', 'strengths', 'status', 'activeYears'] },
      // Skill-ek
      { action: 'find', subject: 'api::skill.skill' },
      { action: 'findOne', subject: 'api::skill.skill' },
      // Konfiguráció
      { action: 'find', subject: 'api::configuration.configuration' },
      { action: 'findOne', subject: 'api::configuration.configuration' }
    ];
    
    await assignPermissionsToRole(strapi, employerRole.id, employerPermissions);
  }
  
  // 3. Dual szerepkör (Madrih + Employer egyesített jogosultságok)
  let dualRole = await strapi.query('plugin::users-permissions.role').findOne({
    where: { type: 'dual' }
  });
  
  if (!dualRole) {
    dualRole = await strapi.query('plugin::users-permissions.role').create({
      data: {
        name: 'Dual',
        description: 'Dual szerepkör - Madrih ÉS Employer összes jogosultsága',
        type: 'dual'
      }
    });
    
    // Dual jogosultságok = Madrih + Employer union
    const dualPermissions: RolePermission[] = [
      // Madrih profil (saját)
      { action: 'find', subject: 'api::madrih.madrih' },
      { action: 'findOne', subject: 'api::madrih.madrih' },
      { action: 'update', subject: 'api::madrih.madrih', conditions: [{ 'user.id': '$user.id' }] },
      // Employer profil (saját)
      { action: 'find', subject: 'api::employer.employer' },
      { action: 'findOne', subject: 'api::employer.employer' },
      { action: 'update', subject: 'api::employer.employer', conditions: [{ 'user.id': '$user.id' }] },
      // Állások (böngészés + saját kezelése)
      { action: 'create', subject: 'api::job-listing.job-listing' },
      { action: 'find', subject: 'api::job-listing.job-listing' },
      { action: 'findOne', subject: 'api::job-listing.job-listing' },
      { action: 'update', subject: 'api::job-listing.job-listing', conditions: [{ 'employer.user.id': '$user.id' }] },
      { action: 'delete', subject: 'api::job-listing.job-listing', conditions: [{ 'employer.user.id': '$user.id' }] },
      // Jelentkezések (saját madrich ÉS saját hirdetésekhez)
      { action: 'create', subject: 'api::application.application' },
      { action: 'find', subject: 'api::application.application' },
      { action: 'findOne', subject: 'api::application.application' },
      { action: 'update', subject: 'api::application.application' },
      { action: 'delete', subject: 'api::application.application', conditions: [{ 'madrih.user.id': '$user.id' }] },
      // Értékelések (mindkettő irány)
      { action: 'find', subject: 'api::rating.rating' },
      { action: 'findOne', subject: 'api::rating.rating' },
      { action: 'create', subject: 'api::rating.rating' },
      // Skill-ek
      { action: 'find', subject: 'api::skill.skill' },
      { action: 'findOne', subject: 'api::skill.skill' },
      // Konfiguráció
      { action: 'find', subject: 'api::configuration.configuration' },
      { action: 'findOne', subject: 'api::configuration.configuration' }
    ];
    
    await assignPermissionsToRole(strapi, dualRole.id, dualPermissions);
  }
  
  // 4. Admin szerepkör (már létezik, de frissítjük)
  const adminRole = await strapi.query('plugin::users-permissions.role').findOne({
    where: { type: 'admin' }
  });
  
  if (adminRole) {
    // Admin teljes jogosultság minden content type-ra
    await strapi.query('plugin::users-permissions.permission').deleteMany({
      where: { role: adminRole.id }
    });
    
    const allPermissions: RolePermission[] = [
      { action: '*', subject: '*' } // Minden jogosultság
    ];
    
    await assignPermissionsToRole(strapi, adminRole.id, allPermissions);
  }
  
  strapi.log.info('✅ Szerepkörök és jogosultságok sikeresen inicializálva (Madrih, Employer, Dual, Admin)');
}

async function assignPermissionsToRole(strapi: Strapi, roleId: number, permissions: RolePermission[]) {
  for (const perm of permissions) {
    await strapi.query('plugin::users-permissions.permission').create({
      data: {
        action: perm.action,
        subject: perm.subject,
        fields: perm.fields || null,
        conditions: perm.conditions || null,
        role: roleId
      }
    });
  }
}

// src/index.ts bootstrap hook-ban meghívni:
export default {
  async bootstrap({ strapi }: { strapi: Strapi }) {
    await seedRoles(strapi);
  }
};
```

### 3.5 Custom Controllers & Services

#### 3.5.1 Madrih Controller Extensions

```typescript
// src/api/madrih/controllers/madrih.ts
import { factories } from '@strapi/strapi';

export default factories.createCoreController(
  'api::madrih.madrih',
  ({ strapi }) => ({
    // Complete profile validation
    async validate(ctx) {
      const { id } = ctx.params;
      const user = ctx.state.user;

      // Only admins can validate
      if (user.role !== 'admin') {
        return ctx.forbidden('Only admins can validate profiles');
      }

      const madrih = await strapi.entityService.update(
        'api::madrih.madrih',
        id,
        {
          data: {
            isValidated: true,
            validatedBy: user.id,
            validatedAt: new Date(),
          },
        }
      );

      // Send notification email
      await strapi.plugins['email'].services.email.send({
        to: madrih.user.email,
        subject: 'Profilod jóváhagyásra került',
        text: 'Gratulálunk! A profilod jóváhagyásra került...',
      });

      return madrih;
    },

    // Update status based on active years
    async updateStatus(ctx) {
      const { id } = ctx.params;
      // Custom logic to calculate status
      // ...
    },

    // Public gallery - only show validated profiles
    async findPublic(ctx) {
      const { filters, sort, pagination } = ctx.query;

      const madrichim = await strapi.entityService.findMany(
        'api::madrih.madrih',
        {
          filters: {
            ...filters,
            isValidated: true,
            isProfileComplete: true,
          },
          sort,
          pagination,
          populate: ['profilePicture', 'strengths', 'ratings'],
        }
      );

      return madrichim;
    },
  })
);
```

#### 3.5.2 Job Listing Service Extensions

```typescript
// src/api/job-listing/services/job-listing.ts
import { factories } from '@strapi/strapi';

export default factories.createCoreService(
  'api::job-listing.job-listing',
  ({ strapi }) => ({
    // Auto-expire old listings
    async expireOldListings() {
      const now = new Date();
      
      await strapi.db.query('api::job-listing.job-listing').updateMany({
        where: {
          expiresAt: { $lt: now },
          status: 'active',
        },
        data: {
          status: 'closed',
        },
      });
    },

    // Notify relevant madrichim about new job
    async notifyMatchingMadrichim(jobId) {
      const job = await strapi.entityService.findOne(
        'api::job-listing.job-listing',
        jobId,
        {
          populate: ['requiredSkills'],
        }
      );

      // Find madrichim with matching skills
      const madrichim = await strapi.db.query('api::madrih.madrih').findMany({
        where: {
          strengths: { id: { $in: job.requiredSkills.map(s => s.id) } },
          isValidated: true,
          status: job.visibility === 'active-only' ? 'active' : undefined,
        },
        populate: ['user'],
      });

      // Send emails
      for (const madrih of madrichim) {
        await strapi.plugins['email'].services.email.send({
          to: madrih.user.email,
          subject: 'Új munkalehetőség',
          text: `Új munka, ami illeszkedhet a képességeidhez: ${job.title}`,
        });
      }
    },
  })
);
```

### 3.6 API Endpoints

**Public endpoints:**
```
GET    /api/madrichim/public          # Gallery
GET    /api/madrichim/public/:id      # Public profile view
GET    /api/job-listings/public       # Public job listings
GET    /api/job-listings/public/:id   # Public job detail
GET    /api/skills                     # Get all skills (reference data)
```

**Authenticated - Madrih:**
```
GET    /api/madrichim/me              # Own profile
PUT    /api/madrichim/me              # Update own profile
POST   /api/applications              # Apply to job
GET    /api/applications/me           # My applications
GET    /api/job-listings              # Browse jobs (filtered by visibility)
```

**Authenticated - Employer:**
```
GET    /api/employers/me              # Own profile
PUT    /api/employers/me              # Update own profile
POST   /api/job-listings              # Create job listing
PUT    /api/job-listings/:id          # Update own job listing
DELETE /api/job-listings/:id          # Delete own job listing
GET    /api/job-listings/:id/applications  # View applicants
PUT    /api/applications/:id/status   # Update application status
POST   /api/ratings                   # Rate a madrih
```

**Authenticated - Admin:**
```
GET    /api/admin/madrichim/pending   # Pending validation
PUT    /api/admin/madrichim/:id/validate    # Validate profile
PUT    /api/admin/madrichim/:id/reject      # Reject profile
GET    /api/admin/job-listings/pending      # Pending validation
PUT    /api/admin/job-listings/:id/validate # Validate job
PUT    /api/admin/job-listings/:id/reject   # Reject job
GET    /api/admin/stats               # Platform statistics
GET    /api/admin/users               # User management
```

### 3.7 Lifecycle Hooks

```typescript
// src/api/madrih/content-types/madrih/lifecycles.ts
export default {
  // Calculate average rating after rating is created
  async afterCreate(event) {
    const { result } = event;
    // Recalculate average rating
  },

  // Check profile completeness before update
  async beforeUpdate(event) {
    const { data } = event.params;
    
    // Check if all required fields are filled
    const requiredFields = [
      'firstName',
      'lastName',
      'trainingYear',
      'trainingPlace',
      'profilePicture',
    ];
    
    const isComplete = requiredFields.every(field => data[field]);
    
    if (isComplete && !data.isProfileComplete) {
      event.params.data.isProfileComplete = true;
    }
  },
};
```

### 3.8 Plugins

**Required Strapi plugins:**
```json
{
  "@strapi/plugin-users-permissions": "^4.x",
  "@strapi/plugin-upload": "^4.x",
  "@strapi/plugin-email": "^4.x",
  "@strapi/plugin-i18n": "^4.x" // Optional for multi-language
}
```

**Custom plugins/providers:**
- **@strapi-community/strapi-provider-upload-cloudflare** - Cloudflare Images integration
- **strapi-provider-email-azure** - Azure Communication Services email provider
- **Alternatíva:** strapi-provider-email-sendgrid

---

## 4. Database Schema (MariaDB)

### 4.1 Entity Relationship Diagram

```
┌─────────────┐         ┌─────────────┐
│    User     │         │   Madrih    │
├─────────────┤         ├─────────────┤
│ id (PK)     │◄────────┤ id (PK)     │
│ username    │ 1     1 │ user_id(FK) │
│ email       │         │ firstName   │
│ role        │         │ lastName    │
│ ...         │         │ status      │
└─────────────┘         │ ...         │
       │                └─────────────┘
       │                       │
       │                       │ 1
       │                       │
       │                       │ n
       │                ┌─────────────┐
       │                │ Application │
       │                ├─────────────┤
       │                │ id (PK)     │
       │                │ madrih_id   │
       │                │ job_id (FK) │
       │                │ status      │
       │                │ ...         │
       │                └─────────────┘
       │                       │
       │ 1                     │ n
       │                       │
       │                       │ 1
       ▼                       ▼
┌─────────────┐         ┌─────────────┐
│  Employer   │         │ Job Listing │
├─────────────┤         ├─────────────┤
│ id (PK)     │ 1     n │ id (PK)     │
│ user_id(FK) │────────►│ employer_id │
│ companyName │         │ title       │
│ ...         │         │ category    │
└─────────────┘         │ status      │
       │                │ ...         │
       │                └─────────────┘
       │ 1                     │
       │                       │ n
       │                       │
       │                       │ 1
       ▼                       ▼
┌─────────────┐         ┌─────────────┐
│   Rating    │         │    Skill    │
├─────────────┤         ├─────────────┤
│ id (PK)     │         │ id (PK)     │
│ madrih_id   │         │ name        │
│ employer_id │         │ category    │
│ job_id (FK) │         │ ...         │
│ rating      │         └─────────────┘
│ review      │               │
│ ...         │               │ n
└─────────────┘               │
                              │ n
                    ┌─────────────────┐
                    │ Madrih_Skill    │
                    │  (Join Table)   │
                    ├─────────────────┤
                    │ madrih_id (FK)  │
                    │ skill_id (FK)   │
                    └─────────────────┘
```

### 4.2 Indexek és optimalizáció

```sql
-- User lookups
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);

-- Madrih filtering
CREATE INDEX idx_madrichim_status ON madrichim(status);
CREATE INDEX idx_madrichim_validated ON madrichim(is_validated);
CREATE INDEX idx_madrichim_rating ON madrichim(average_rating);

-- Job listing filtering
CREATE INDEX idx_job_listings_status ON job_listings(status);
CREATE INDEX idx_job_listings_category ON job_listings(category);
CREATE INDEX idx_job_listings_dates ON job_listings(start_date, end_date);
CREATE INDEX idx_job_listings_visibility ON job_listings(visibility);

-- Application tracking
CREATE INDEX idx_applications_madrih ON applications(madrih_id);
CREATE INDEX idx_applications_job ON applications(job_listing_id);
CREATE INDEX idx_applications_status ON applications(status);

-- Full-text search (MariaDB FULLTEXT INDEX)
CREATE INDEX idx_job_listings_search ON job_listings 
  USING gin(to_tsvector('hungarian', title || ' ' || description));
  
CREATE INDEX idx_madrichim_search ON madrichim 
  USING gin(to_tsvector('hungarian', first_name || ' ' || last_name || ' ' || bio));
```

---

## 5. Deployment & Infrastructure

### 5.1 Hosting stratégia (Azure + Cloudflare - Költségmentes/Kedvezményes)

**Költségkeretek:**
- Azure: **2000 USD/év kredit** (Visual Studio Subscription / Azure for Students / Galileo program)
- Cloudflare: **Ingyenes tier** + Pro ($20/hó opcionális)
- Cél: **$0-50/hó üzemeltetési költség**

---

#### **Frontend (React + Vite)**

**Cloudflare Pages** ✅ INGYENES
- **Előnyök:**
  - Unlimited bandwidth (ingyenes)
  - Automatikus CI/CD (GitHub/GitLab integráció)
  - Global CDN (300+ városban)
  - Automatic HTTPS (SSL cert)
  - Preview deployments (PR-ekhez)
  - Környezeti változók kezelése
  - **500 builds/month ingyenes**
  
- **Alternatíva:** Azure Static Web Apps (ingyenes tier, 100 GB/hó bandwidth)

**Deploy:**
```bash
# Cloudflare Pages - automatikus GitHub integráció
# Build command: npm run build
# Output directory: dist
```

---

#### **Backend (Strapi)**

**Azure App Service** (Free/B1 tier, Azure kredit)
- **Free tier (F1):**
  - 1 GB RAM, 1 GB storage
  - 60 perc/nap CPU idő
  - **INGYENES** kis forgalomhoz

- **Basic tier (B1) ha kell:**
  - 1.75 GB RAM, 10 GB storage
  - ~$13/hó **DE Azure kreditből fedezve!**
  - Always-on, custom domain, SSL
  
- **Deploy opciók:**
  1. Azure App Service (Docker container)
  2. **Azure Container Apps** (Serverless, csak használatkor fizetsz)
  
**Alternatíva - Cloudflare Workers + D1:**
- Cloudflare Workers (100k requests/nap ingyenes)
- Cloudflare D1 (SQLite, 5 GB ingyenes)
- **NEM ajánlott Strapi-hoz**, inkább custom Node.js backend-hez

---

#### **Database**

**Azure Database for MariaDB** (Managed service, Azure kredit felhasználható)

- **Free tier:**
  - **Burstable B1ms** (1 vCore, 2 GB RAM)
  - **750 óra/hónap ingyenes** (12 hónapig)
  - **32 GB storage ingyenes**
  - Automated backups
  - Geo-redundáns tárolás opció
  
- **Korlátok után:**
  - B1ms: ~$12/hó ← **Azure kreditből fizetve**
  - 32 GB storage után: $0.115/GB/hó
  
- **Konfiguráció:**
  - MariaDB 10.11+
  - Public IP + Firewall rules
  - SSL connection required

**Alternatíva:**
- **PlanetScale** (Serverless MySQL/MariaDB compatible) - 5 GB ingyenes
- **DigitalOcean Managed MariaDB** - $15/hó (1 GB RAM)

---

#### **File Storage (Képfeltöltés)**

**Cloudflare Images** ✅ INGYENES (Galileo program)

- **Ingyenes tier:**
  - **100,000 képek tárolása**
  - **100,000 transform/hónap**
  - Automatic optimization (WebP, AVIF)
  - Global CDN delivery
  - Lazy loading support
  
- **Korlátok után:**
  - $5/100k képek/hó (túl nagy valószínűleg nem lesz MVP-ben)

**Alternatíva:**
- **Azure Blob Storage** - 5 GB ingyenes (12 hó), utána ~$0.02/GB/hó
- **Cloudinary** (ha mégis) - 25 GB ingyenes, de drágább utána

---

#### **Email Service**

**Azure Communication Services - Email** ✅ Azure kredit

- **Ingyenes tier:**
  - **500 email/hónap ingyenes**
  - Custom domain support (madrich-job-board.com)
  - Delivery tracking
  - SMTP vagy REST API
  
- **Korlátok után:**
  - $0.00025/email (~$0.25/1000 email) ← **Azure kreditből**
  
**Alternatíva:**
- **SendGrid** (Azure Marketplace) - 25k email/hó ingyenes (első 12 hó)
- **Resend** - 3000 email/hó ingyenes (külső szolgáltatás)

---

#### **Authentication**

**Strapi Users & Permissions Plugin** ✅ INGYENES

- **Native features:**
  - **Unlimited users** (no MAU limits)
  - Social login (Google, Facebook, GitHub, Discord, etc.)
  - Email/password auth with confirmation
  - JWT tokens with refresh token support
  - Role-based access control (RBAC)
  - User management in admin panel
  - Password reset flow
  
- **Benefits:**
  - No external service costs
  - Data sovereignty (all in your database)
  - Full customization control
  - No vendor lock-in

---

#### **Monitoring & Logging**

**Azure Application Insights** (Azure kredit)
- **Ingyenes tier:**
  - 5 GB/hó ingestion
  - 90 napos megőrzés
  - Application performance monitoring
  - Custom telemetry
  
**Cloudflare Analytics** ✅ INGYENES
- Frontend analytics
- Bandwidth tracking
- Bot detection

**Alternatíva:**
- **Sentry** (Error tracking) - 5k events/hó ingyenes

---

### 5.2 Költségbecslés

| Szolgáltatás | Tier | Költség | Fedezet |
|--------------|------|---------|---------|
| **Cloudflare Pages** | Ingyenes | $0 | - |
| **Azure App Service** | F1 (Free) → B1 | $0-13/hó | Azure kredit |
| **Azure Database for MariaDB** | B1ms | $0 (12 hó) → $12/hó | Azure kredit |
| **Cloudflare Images** | 100k/hó | $0 | Ingyenes |
| **Azure Communication Services** | Email | $0-5/hó | Azure kredit |
| **Strapi Users & Permissions** | Native | $0 | Beépített |
| **Azure App Insights** | 5 GB/hó | $0 | Azure kredit |
| **Domain (.hu vagy .com)** | - | ~$10-15/év | Egyszer kifizetendő |
| **ÖSSZESEN (MVP)** | - | **~$0-18/hó** | 2000 USD Azure kredit |

**Hosszú távú (2. év után):**
- Azure kredit újraindul (ha van subscription)
- MariaDB: $12/hó (~$144/év)
- App Service B1: $13/hó (~$156/év)
- **Összesen: ~$300-400/év** (ha nincs több Azure kredit)

---

### 5.3 Environment Variables

**Frontend (.env - Cloudflare Pages):**
```bash
VITE_API_URL=https://api-madrich.azurewebsites.net
VITE_CLOUDFLARE_IMAGES_ACCOUNT_HASH=...
```

**Backend (.env - Azure App Service):**
```bash
# Strapi
HOST=0.0.0.0
PORT=8080
APP_KEYS=...
API_TOKEN_SALT=...
ADMIN_JWT_SECRET=...
TRANSFER_TOKEN_SALT=...
JWT_SECRET=...

# Azure Database for MariaDB
DATABASE_CLIENT=mysql
DATABASE_HOST=madrich-db.mariadb.database.azure.com
DATABASE_PORT=3306
DATABASE_NAME=madrich_job_board
DATABASE_USERNAME=madrich_admin
DATABASE_PASSWORD=...
DATABASE_SSL=true

# OAuth Providers
GOOGLE_CLIENT_ID=your-google-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=GOCSPX-...
FACEBOOK_APP_ID=123456789012345
FACEBOOK_APP_SECRET=abcdef0123456789...

# Cloudflare Images
CLOUDFLARE_IMAGES_ACCOUNT_ID=...
CLOUDFLARE_IMAGES_API_TOKEN=...
CLOUDFLARE_IMAGES_ACCOUNT_HASH=...

# Azure Communication Services (Email)
AZURE_COMMUNICATION_CONNECTION_STRING=...
EMAIL_FROM=noreply@madrich-job-board.com
EMAIL_FROM_NAME=Madrih Job Board

# Strapi Admin
ADMIN_PATH=/admin
```

---

### 5.4 Deployment útmutató

#### **1. Azure Database for MariaDB setup**

```bash
# Azure CLI telepítése: https://aka.ms/installazurecli

# Bejelentkezés
az login

# Resource group létrehozása
az group create --name madrich-rg --location westeurope

# MariaDB Server létrehozása (Managed service)
az mariadb server create \
  --resource-group madrich-rg \
  --name madrich-db \
  --location westeurope \
  --admin-user madrich_admin \
  --admin-password YourStrongPassword123! \
  --sku-name B_Gen5_1 \
  --storage-size 51200 \
  --version 10.3 \
  --ssl-enforcement Enabled

# Database létrehozása
az mariadb db create \
  --resource-group madrich-rg \
  --server-name madrich-db \
  --name madrich_job_board

# Firewall rule (Azure szolgáltatások engedélyezése)
az mariadb server firewall-rule create \
  --resource-group madrich-rg \
  --server-name madrich-db \
  --name AllowAzureServices \
  --start-ip-address 0.0.0.0 \
  --end-ip-address 0.0.0.0
```

#### **2. Azure App Service (Strapi backend)**

**Opció A: Web App for Containers (Docker)**

```bash
# Azure Container Registry létrehozása (opcionális)
az acr create \
  --resource-group madrich-rg \
  --name madrichacr \
  --sku Basic

# App Service Plan (B1 tier)
az appservice plan create \
  --name madrich-plan \
  --resource-group madrich-rg \
  --is-linux \
  --sku B1

# Web App létrehozása
az webapp create \
  --resource-group madrich-rg \
  --plan madrich-plan \
  --name api-madrich \
  --deployment-container-image-name node:18-alpine

# Environment variables beállítása
az webapp config appsettings set \
  --resource-group madrich-rg \
  --name api-madrich \
  --settings DATABASE_HOST="madrich-db.mariadb.database.azure.com" \
             DATABASE_PORT="3306" \
             DATABASE_NAME="madrich_job_board" \
             DATABASE_CLIENT="mysql" \
             # ... többi változó
```

**Opció B: GitHub Actions deployment**

`.github/workflows/deploy-backend.yml`:
```yaml
name: Deploy Strapi to Azure

on:
  push:
    branches: [main]
    paths:
      - 'backend/**'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: |
          cd backend
          npm ci
      
      - name: Build Strapi
        run: |
          cd backend
          npm run build
        env:
          NODE_ENV: production
      
      - name: Deploy to Azure Web App
        uses: azure/webapps-deploy@v2
        with:
          app-name: 'api-madrich'
          publish-profile: ${{ secrets.AZURE_WEBAPP_PUBLISH_PROFILE }}
          package: backend
```

#### **3. Cloudflare Pages (Frontend)**

**Automatikus GitHub integráció:**

1. **Cloudflare Dashboard** → Pages → Connect to Git
2. **Repository kiválasztása**: `madrich-job-board`
3. **Build settings**:
   - Build command: `npm run build`
   - Build output directory: `dist`
   - Root directory: `frontend/`
4. **Environment variables** hozzáadása (Production + Preview)
5. **Deploy** - automatikus minden push-ra

**Vagy CLI-ből (Wrangler):**

```bash
# Wrangler telepítése
npm install -g wrangler

# Bejelentkezés
wrangler login

# Deploy
cd frontend
npm run build
wrangler pages deploy dist --project-name=madrich-job-board
```

#### **4. Cloudflare Images setup**

```bash
# Cloudflare Dashboard → Images → API Tokens
# Account ID és API Token másolása

# Strapi plugin konfiguráció (config/plugins.ts)
module.exports = {
  upload: {
    config: {
      provider: 'cloudflare-images',
      providerOptions: {
        accountId: process.env.CLOUDFLARE_IMAGES_ACCOUNT_ID,
        apiToken: process.env.CLOUDFLARE_IMAGES_API_TOKEN,
        accountHash: process.env.CLOUDFLARE_IMAGES_ACCOUNT_HASH,
      },
    },
  },
};
```

#### **5. Azure Communication Services (Email)**

```bash
# Communication Service létrehozása
az communication create \
  --name madrich-communication \
  --location global \
  --data-location Europe \
  --resource-group madrich-rg

# Connection string lekérése
az communication list-key \
  --name madrich-communication \
  --resource-group madrich-rg \
  --query primaryConnectionString -o tsv

# Email domain hozzáadása (Azure Portal-on keresztül)
# Communication Services → Email → Domains → Add Azure Managed Domain
```

#### **6. Custom domain setup**

**Cloudflare Pages (Frontend):**
1. Cloudflare Pages → Custom domains → Add domain
2. DNS records automatikusan beállítódnak (ha Cloudflare-en a domain)

**Azure App Service (Backend API):**
1. Azure Portal → App Service → Custom domains
2. CNAME rekord hozzáadása: `api.madrich-job-board.com` → `api-madrich.azurewebsites.net`
3. SSL certificate (ingyenes managed certificate)

---

### 5.5 CI/CD Pipeline

**GitHub Actions - Teljes pipeline:**

`.github/workflows/deploy.yml`:
```yaml
name: Deploy Full Stack

on:
  push:
    branches: [main]

jobs:
  deploy-backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Azure
        # ... (lásd fent)
  
  deploy-frontend:
    runs-on: ubuntu-latest
    needs: deploy-backend
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Cloudflare Pages
        uses: cloudflare/pages-action@v1
        with:
          apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          accountId: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
          projectName: madrich-job-board
          directory: frontend/dist
          gitHubToken: ${{ secrets.GITHUB_TOKEN }}
```

---

### 5.6 Monitoring & Alerts

**Azure Application Insights:**
```bash
# Application Insights létrehozása
az monitor app-insights component create \
  --app madrich-insights \
  --location westeurope \
  --resource-group madrich-rg \
  --application-type web

# Instrumentation key App Service-hez
az webapp config appsettings set \
  --resource-group madrich-rg \
  --name api-madrich \
  --settings APPLICATIONINSIGHTS_CONNECTION_STRING="..."
```

**Cloudflare Analytics:**
- Automatikusan elérhető Cloudflare Pages-ben
- Real-time visitor stats
- Bandwidth usage
- Performance metrics

---

# Email (Resend)
EMAIL_PROVIDER=resend
RESEND_API_KEY=re_...
EMAIL_DEFAULT_FROM=noreply@madrich-job-board.com

# URLs
FRONTEND_URL=https://madrich-job-board.com
```

### 5.3 CI/CD Pipeline

**GitHub Actions - Frontend:**
```yaml
# .github/workflows/frontend-deploy.yml
name: Deploy Frontend

on:
  push:
    branches: [main]
    paths:
      - 'frontend/**'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: cd frontend && npm ci
      - run: cd frontend && npm run build
      - uses: amondnet/vercel-action@v20
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
```

**GitHub Actions - Backend:**
```yaml
# .github/workflows/backend-deploy.yml
name: Deploy Backend

on:
  push:
    branches: [main]
    paths:
      - 'backend/**'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Railway
        uses: bervProject/railway-deploy@main
        with:
          railway_token: ${{ secrets.RAILWAY_TOKEN }}
          service: 'backend'
```

### 5.4 Monitoring & Logging

**Application Monitoring:**
- **Sentry** - Error tracking
  - Frontend errors
  - Backend exceptions
  - Performance monitoring

**Analytics:**
- **Plausible / Umami** - Privacy-friendly analytics
- **Mixpanel** - Event tracking (user actions)

**Uptime Monitoring:**
- **UptimeRobot** - Free tier, 50 monitors
- Alert via email/SMS on downtime

**Logging:**
- **Railway/Render built-in logs**
- **Papertrail** - Centralized logging (optional)

---

## 6. Security

### 6.1 Authentication & Authorization

**Strapi Users & Permissions Security:**
- Multi-factor authentication (2FA via plugins)
- Session management with JWT
- JWT with configurable expiry (7 days default)
- Refresh token support
- Brute force protection via rate limiting
- Password hashing with bcrypt
- Email confirmation flow
- Password reset with secure tokens

**Strapi Security:**
- JWT validation via Users & Permissions plugin
- Role-based access control (RBAC)
- API rate limiting
- CORS configuration

```typescript
// config/middlewares.ts
export default [
  'strapi::errors',
  {
    name: 'strapi::security',
    config: {
      contentSecurityPolicy: {
        directives: {
          'img-src': ['self', 'data:', 'blob:', 'res.cloudinary.com'],
        },
      },
    },
  },
  {
    name: 'strapi::cors',
    config: {
      origin: [process.env.FRONTEND_URL],
      headers: ['Content-Type', 'Authorization'],
    },
  },
  {
    name: 'strapi::poweredBy',
    config: {
      poweredBy: 'Madrich Job Board',
    },
  },
  'strapi::logger',
  'strapi::query',
  'strapi::body',
  'strapi::session',
  'strapi::favicon',
  'strapi::public',
];
```

### 6.2 Data Protection

**GDPR Compliance:**
- User data export functionality
- Right to be forgotten (account deletion)
- Clear privacy policy
- Cookie consent banner
- Data retention policies

**Sensitive Data:**
- Phone numbers encrypted at rest
- Email addresses hashed for search
- PII access logged
- Admin actions audited

**File Upload Security:**
- File type validation (only images)
- File size limits (max 5 MB)
- Virus scanning (Cloudinary auto-scan)
- CDN with signed URLs for private files

### 6.3 API Security

**Rate Limiting:**
```typescript
// config/middlewares.ts
import rateLimit from 'express-rate-limit';

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // Limit each IP to 100 requests per windowMs
});

export default [
  // ...
  { resolve: limiter },
];
```

**Input Validation:**
- All inputs validated with Zod schemas
- SQL injection protection (ORM)
- XSS prevention (sanitize HTML)

---

## 7. Performance Optimization

### 7.1 Frontend

**Code Splitting:**
```typescript
// Lazy load routes
const AdminPanel = lazy(() => import('./pages/admin/AdminPanel'));
const JobDetail = lazy(() => import('./pages/jobs/JobDetail'));
```

**Image Optimization:**
- Cloudinary auto-optimization
- Lazy loading images
- WebP format with fallback
- Responsive images

**Caching Strategy:**
- TanStack Query for API caching
- Service Worker for offline support (optional)
- Browser caching headers

**Bundle Optimization:**
- Tree shaking (Vite automatic)
- Minification (production build)
- Gzip/Brotli compression (Vercel automatic)

### 7.2 Backend

**Database Query Optimization:**
```typescript
// Use populate strategically
const madrichim = await strapi.entityService.findMany('api::madrih.madrih', {
  populate: {
    profilePicture: {
      fields: ['url', 'formats'],
    },
    strengths: {
      fields: ['name'],
    },
  },
  fields: ['firstName', 'lastName', 'bio', 'averageRating'],
});
```

**Pagination:**
- Always paginate list endpoints
- Default page size: 25
- Max page size: 100

**Caching:**
- Redis for API response caching (optional for later)
- HTTP cache headers

---

## 8. Testing Strategy

### 8.1 Frontend Testing

**Unit Tests (Vitest):**
- Component logic
- Utility functions
- Custom hooks

**Integration Tests (React Testing Library):**
- Form submissions
- User interactions
- API mocking with MSW

**E2E Tests (Playwright - optional):**
- Critical user flows
- Registration & onboarding
- Job application flow

### 8.2 Backend Testing

**Unit Tests:**
- Service functions
- Custom controllers
- Utilities

**Integration Tests:**
- API endpoints
- Authentication flow
- Database operations

**Load Testing (Artillery - pre-launch):**
- Concurrent user simulation
- API performance benchmarks

---

## 9. Documentation

### 9.1 API Documentation

**Strapi REST API Documentation:**
- Auto-generated from content types
- Available at `/api/documentation`
- Swagger/OpenAPI format

**Custom endpoint documentation:**
- JSDoc comments in controllers
- Postman collection

### 9.2 Code Documentation

**Frontend:**
- Component prop types with JSDoc
- README per feature module

**Backend:**
- Service function documentation
- Lifecycle hooks explained
- Custom middleware documentation

---

## 10. Következő lépések

1. **Projekt inicializáció**
   - [ ] GitHub repository létrehozása
   - [ ] Frontend scaffold (Vite + React + TypeScript)
   - [ ] Backend scaffold (Strapi with MariaDB)
   - [ ] OAuth providers beállítása (Google, Facebook)

2. **Fejlesztői környezet setup**
   - [ ] Docker compose (MariaDB 10.11+ local)
   - [ ] ESLint + Prettier
   - [ ] Git hooks (Husky)

3. **Core fejlesztés megkezdése**
   - [ ] Strapi content types létrehozása
   - [ ] Strapi Users & Permissions konfigurálása
   - [ ] Basic routing és layout

---

**Dokumentum vége**
