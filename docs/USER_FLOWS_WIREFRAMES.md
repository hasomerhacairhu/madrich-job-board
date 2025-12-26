# User Flows & Wireframe Descriptions
## Madrih Job Board Platform

**Verzió:** 1.5  
**Dátum:** 2025-12-25

---

## 1. Általános design elvek

### 1.1 Design system alapok

**Színpaletta:**
- **Primary:** Somer kék (#2563EB vagy organizáció brand színe)
- **Secondary:** Meleg sárga/narancs (aktivitást, közösséget szimbolizál)
- **Success:** Zöld (#10B981)
- **Warning:** Sárga (#F59E0B)
- **Error:** Piros (#EF4444)
- **Neutral:** Szürke skála (#F9FAFB → #111827)

**Typography:**
- **Heading:** Inter vagy Poppins (modern, clean)
- **Body:** Inter vagy System UI
- **Sizes:** 
  - H1: 2.5rem (40px)
  - H2: 2rem (32px)
  - H3: 1.5rem (24px)
  - Body: 1rem (16px)
  - Small: 0.875rem (14px)

**Spacing:**
- 4px alap grid
- Margins: 8px, 16px, 24px, 32px, 48px, 64px

**Components (shadcn/ui):**
- Button variants: default, outline, ghost, destructive
- Input, Textarea, Select
- Card, Badge, Avatar
- Dialog, Sheet (mobile drawer)
- Toast notifications
- Progress bar

### 1.2 Responsive breakpoints

- **Mobile:** < 640px (sm)
- **Tablet:** 640px - 1024px (md, lg)
- **Desktop:** > 1024px (xl)

---

## 2. Layout struktúra

### 2.1 Public Layout

**Header (Navigation):**
```
┌─────────────────────────────────────────────────────────┐
│  [Logo]    Állások    Madrihok    Rólunk    [Bejelentkezés] [Regisztráció] │
└─────────────────────────────────────────────────────────┘
```

**Mobile Header:**
```
┌─────────────────────────────────────┐
│  [Hamburger Menu]   [Logo]   [User] │
└─────────────────────────────────────┘
```

**Footer:**
```
┌─────────────────────────────────────────────────────────┐
│  Hasomer Hacair © 2025                                  │
│  ÁSZF | Adatvédelem | Kapcsolat | Facebook | Instagram  │
└─────────────────────────────────────────────────────────┘
```

### 2.2 Authenticated Layout (Dashboard)

**Sidebar (Desktop):**
```
┌─────────────┐
│  [Logo]     │
│  [Avatar]   │
│  Név        │
│             │
│  Dashboard  │
│  Profil     │
│  Állások    │
│  (role specific menu) │
│             │
│  Kijelentkezés       │
└─────────────┘
```

**Mobile:** Bottom navigation vagy hamburger menu

---

## 3. Landing Page (Főoldal)

### 3.1 Hero Section

**Layout:**
```
┌───────────────────────────────────────────────────────────────┐
│                                                               │
│   [Háttérkép: Madrih közösség, tábor, programok]            │
│                                                               │
│   H1: "Találd meg a következő munkád madrihként"             │
│   H2: "Összekapcsoljuk a képzett ifjúsági vezetőket          │
│        közösségi munkákkal"                                   │
│                                                               │
│   [CTA gomb: "Regisztráció madrihként"] [CTA: "Állásfeladás"]│
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

### 3.2 Features Section

**3 oszlopos layout (desktop), stack (mobile):**

```
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   [Icon]     │  │   [Icon]     │  │   [Icon]     │
│   Madrihok   │  │  Munkaadók   │  │   Közösség   │
│              │  │              │  │              │
│   Találj     │  │  Találj      │  │  Erősítsd    │
│   alkalmi    │  │  megbízható  │  │  a közösségi │
│   munkát     │  │  munkaerőt   │  │  köteléket   │
└──────────────┘  └──────────────┘  └──────────────┘
```

### 3.3 Statistics Section

```
┌─────────────────────────────────────────────────────┐
│   [Szám animáció]    [Szám]       [Szám]            │
│   250+ Madrih        150+ Munka   4.8/5 Értékelés   │
└─────────────────────────────────────────────────────┘
```

### 3.4 How It Works (Process)

**Timeline / Steps:**
```
1. [Icon: Regisztráció]  →  2. [Icon: Profil]  →  3. [Icon: Böngészés]  →  4. [Icon: Munka]
   Regisztrálj              Töltsd ki            Böngészd az           Kezdj dolgozni!
                            a profilod           állásokat
```

### 3.5 Latest Jobs Preview

**Kártya lista (4 állás):**
```
┌────────────────────────────────────┐  ┌────────────────────────────────────┐
│  [Kategória badge]                 │  │  [Kategória badge]                 │
│  Állás címe                        │  │  Állás címe                        │
│  Rövid leírás...                   │  │  Rövid leírás...                   │
│  💰 5000 Ft/óra  📍 Budapest      │  │  💰 3000 Ft/óra  📍 Online        │
│  [Részletek gomb]                  │  │  [Részletek gomb]                  │
└────────────────────────────────────┘  └────────────────────────────────────┘
```

[Összes állás megtekintése gomb]

### 3.6 CTA Section

```
┌─────────────────────────────────────────────────────────┐
│   Készen állsz?                                         │
│   [Nagy CTA gomb: "Kezdj hozzá most"]                   │
└─────────────────────────────────────────────────────────┘
```

---

## 4. User Flow: Madrih Regisztráció és Onboarding

### 4.1 Regisztráció (Strapi Authentication)

**Képernyő 1: Szerepkör választás**
```
┌─────────────────────────────────────────────┐
│  Regisztráció                               │
│                                             │
│  Ki vagy?                                   │
│                                             │
│  ┌───────────────────┐  ┌──────────────┐   │
│  │  [Icon: Madrih]   │  │ [Icon: Employer] │
│  │  Madrih vagyok    │  │ Munkaadó vagyok│
│  │  (munkakereső)    │  │                │
│  └───────────────────┘  └──────────────┘   │
└─────────────────────────────────────────────┘
```

**Képernyő 2: Auth (email/social)**
```
┌─────────────────────────────────────────────┐
│  Regisztráció - Madrih                      │
│                                             │
│  [Google gomb: Regisztráció Google-lal]    │
│                                             │
│  --- vagy ---                               │
│                                             │
│  Email: [___________________]               │
│  Jelszó: [___________________]              │
│  Jelszó megerősítése: [___________________] │
│                                             │
│  [Regisztráció gomb]                        │
│                                             │
│  Már van fiókod? [Bejelentkezés]            │
└─────────────────────────────────────────────┘
```

### 4.2 Onboarding Wizard

**Progress bar mindenhol látható:**
```
┌─────────────────────────────────────────────┐
│  ●─────○─────○─────○─────○                  │
│  1/5    2/5   3/5   4/5   5/5               │
└─────────────────────────────────────────────┘
```

**Step 1: Alapadatok**
```
┌─────────────────────────────────────────────┐
│  [Progress: 1/5]                            │
│                                             │
│  Profil létrehozása                         │
│                                             │
│  [Avatar upload: Klikk vagy drag & drop]    │
│                                             │
│  Keresztnév: [___________________]          │
│  Vezetéknév: [___________________]          │
│  Telefonszám: [___________________]         │
│  (opcionális)                               │
│                                             │
│  [Vissza]  [Tovább gomb]                    │
└─────────────────────────────────────────────┘
```

**Step 2: Madrihi háttér**
```
┌─────────────────────────────────────────────┐
│  [Progress: 2/5]                            │
│                                             │
│  Madrihi háttér                             │
│                                             │
│  Képzés éve: [dropdown: 2015-2025]          │
│  Képzés helye: [dropdown]                   │
│    ○ Szarvas                                │
│    ○ Somer                                  │
│    ○ Hánoár                                 │
│    ○ Sáhár                                  │
│    ○ Egyéb: [_______]                       │
│                                             │
│  [Vissza]  [Tovább]                         │
└─────────────────────────────────────────────┘
```

**Step 3: Aktív évek**
```
┌─────────────────────────────────────────────┐
│  [Progress: 3/5]                            │
│                                             │
│  Aktív madrihi évek                         │
│                                             │
│  [+ Időszak hozzáadása gomb]                │
│                                             │
│  ┌─────────────────────────────────────┐   │
│  │ Szervezet: [_______________]        │   │
│  │ Időszak:                            │   │
│  │   Kezdés: [date picker]             │   │
│  │   ☑ Jelenleg is aktív               │   │
│  │   Befejezés: [date picker]          │   │
│  │ Szerep: [______________] (opcionális)│  │
│  │                          [Törlés ×] │   │
│  └─────────────────────────────────────┘   │
│                                             │
│  [Vissza]  [Tovább]                         │
└─────────────────────────────────────────────┘
```

**Step 4: Képességek**
```
┌─────────────────────────────────────────────┐
│  [Progress: 4/5]                            │
│                                             │
│  Képességek és erősségek                    │
│                                             │
│  Madrihi erősségek (MadrihSkill):           │
│  (több választható)                         │
│                                             │
│  ☑ Csoportvezetés   ☑ Játékvezetés         │
│  ☐ Programszervezés ☑ Konfliktuskezelés    │
│  ☑ Táborszervezés   ☐ Zenei képzettség     │
│  ☐ Sportvezetés     ☑ Kézműves foglalkozás │
│  ... [További madrihi készségek]            │
│                                             │
│  Civil szakmai kompetenciák (CivilSkill):   │
│  (több választható)                         │
│                                             │
│  ☑ Microsoft Office  ☐ Adobe Photoshop     │
│  ☐ Videószerkesztés  ☑ Grafikai tervezés   │
│  ☐ Webfejlesztés     ☐ Projektmenedzsment  │
│  ... [További civil készségek]              │
│                                             │
│  [Vissza]  [Tovább]                         │
└─────────────────────────────────────────────┘
```

**Step 5: Nyelvek**
```
┌─────────────────────────────────────────────┐
│  [Progress: 5/5]                            │
│                                             │
│  Nyelvek                                    │
│                                             │
│  Nyelvek:                                   │
│  [+ Nyelv hozzáadása]                       │
│                                             │
│  ┌─────────────────────────────────────┐   │
│  │ Nyelv: [dropdown: Magyar]           │   │
│  │ Szint: [dropdown: C2]               │   │
│  │                          [Törlés ×] │   │
│  └─────────────────────────────────────┘   │
│                                             │
│  Bemutatkozás (opcionális):                 │
│  [Text area: Max 500 karakter]              │
│                                             │
│  [Vissza]  [Profil elküldése]               │
└─────────────────────────────────────────────┘
```

**Step 6: Kész (Confirmation)**
```
┌─────────────────────────────────────────────┐
│  [Success icon: ✓]                          │
│                                             │
│  Köszönjük a regisztrációt!                 │
│                                             │
│  A profilod elküldésre került validálásra.  │
│  Email értesítést kapsz, amikor az          │
│  adminisztrátoraink jóváhagyták.            │
│                                             │
│  Addig is böngészheted az állásokat!        │
│                                             │
│  [Tovább a dashboardhoz]                    │
└─────────────────────────────────────────────┘
```

---

## 5. User Flow: Állásböngészés és Jelentkezés

### 5.1 Állások oldal

**Layout:**
```
┌─────────────┬───────────────────────────────────────────┐
│  Szűrők     │  Állások listája                          │
│             │                                           │
│ Kategória:  │  [Search bar: Keresés...]                │
│ ☐ Tábor     │                                           │
│ ☐ Rendezv.  │  ┌───────────────────────────────────┐   │
│ ☐ Gyerekfel │  │ [Badge: Táborvezetés]             │   │
│ ☐ Oktatás   │  │ Madrichok kerestetnek nyári táborra│   │
│             │  │ Szarvas Tábor • 2025.07.01-07.20  │   │
│ Díjazás:    │  │ 💰 4000 Ft/óra  📍 Szarvas        │   │
│ Min: [____] │  │ [Részletek] [Gyors jelentkezés]   │   │
│             │  └───────────────────────────────────┘   │
│ Dátum:      │                                           │
│ [Date range]│  ┌───────────────────────────────────┐   │
│             │  │ [Badge: Gyerekfelügyelet]         │   │
│ Státusz:    │  │ Bébiszitter hétvégente             │   │
│ ○ Aktív     │  │ Goldberger család • Rugalmas idő   │   │
│ ○ Veterán   │  │ 💰 3500 Ft/óra  📍 Budapest XIII.  │   │
│             │  │ [Részletek] [Gyors jelentkezés]   │   │
│ [Szűrők    │  └───────────────────────────────────┘   │
│  törlése]   │                                           │
│             │  [Load more / Pagination]                 │
└─────────────┴───────────────────────────────────────────┘
```

**Mobile:** Szűrők collapse/drawer-ben

### 5.2 Állás részletek oldal

```
┌───────────────────────────────────────────────────────┐
│  [Vissza gomb]                                        │
│                                                       │
│  [Badge: Kategória]                                   │
│  H1: Állás címe                                       │
│                                                       │
│  ┌─────────────────────────────────────────────────┐ │
│  │  [Avatar] Munkaadó neve                         │ │
│  │  Szervezet típusa • 15 hirdetés eddig           │ │
│  └─────────────────────────────────────────────────┘ │
│                                                       │
│  💰 Díjazás: 4000 Ft/óra                             │
│  📅 Időpont: 2025.07.01 - 2025.07.20                 │
│  📍 Helyszín: Szarvas                                │
│  ⏰ Időtartam: 3 hét, napi 8 óra                     │
│                                                       │
│  Leírás:                                             │
│  [Richtext content]                                  │
│                                                       │
│  Szükséges madrihi készségek (MadrihSkill):         │
│  [Badge: Csoportvezetés] [Badge: Játékvezetés] ...  │
│                                                       │
│  Követelmények:                                      │
│  - Legalább 1 év tapasztalat                         │
│  - Angol nyelv B2                                    │
│  - ...                                               │
│                                                       │
│  Kapcsolattartó:                                     │
│  Név: [...]                                          │
│  Email: [...]                                        │
│  Telefon: [...]                                      │
│                                                       │
│  [Jelentkezem gomb - nagy, primary]                  │
│                                                       │
└───────────────────────────────────────────────────────┘
```

### 5.3 Jelentkezési dialog

```
┌─────────────────────────────────────────────┐
│  ×  Jelentkezés                             │
│                                             │
│  Állás: [Állás címe]                        │
│                                             │
│  A profilod automatikusan mellékelve lesz.  │
│                                             │
│  Motivációs levél (opcionális):             │
│  ┌─────────────────────────────────────┐   │
│  │ Miért lennél jó erre a munkára?     │   │
│  │                                     │   │
│  │                                     │   │
│  └─────────────────────────────────────┘   │
│  [500/1000 karakter]                        │
│                                             │
│  [Mégse]  [Jelentkezés elküldése]           │
└─────────────────────────────────────────────┘
```

**Success toast:**
```
✓ Jelentkezés elküldve!
  Emailt fogsz kapni, amikor a munkaadó megtekinti.
```

---

## 6. User Flow: Madrih Dashboard

### 6.1 Dashboard főoldal

```
┌───────────────────────────────────────────────────────┐
│  Üdv, [Keresztnév]! 👋                                │
│                                                       │
│  ┌───────────────┬───────────────┬───────────────┐   │
│  │ [Icon] 12     │ [Icon] 3      │ [Icon] 4.8    │   │
│  │ Jelentkezés   │ Megtekintve   │ Értékelésed   │   │
│  └───────────────┴───────────────┴───────────────┘   │
│                                                       │
│  Profil státusz:                                     │
│  ┌─────────────────────────────────────────────────┐ │
│  │ ⚠️ A profilod validálásra vár                   │ │
│  │   Az adminok hamarosan átnézik.                 │ │
│  └─────────────────────────────────────────────────┘ │
│                                                       │
│  Legfrissebb állások neked:                          │
│  ┌─────────────────────────────────────────────────┐ │
│  │ [Állás kártya 1]                                │ │
│  └─────────────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────┐ │
│  │ [Állás kártya 2]                                │ │
│  └─────────────────────────────────────────────────┘ │
│                                                       │
│  [Összes állás megtekintése]                         │
└───────────────────────────────────────────────────────┘
```

### 6.2 Jelentkezéseim oldal

**Tabs:**
```
[Összes] [Elküldve] [Megtekintve] [Elfogadva] [Elutasítva]
```

**Lista:**
```
┌───────────────────────────────────────────────────────┐
│  ┌─────────────────────────────────────────────────┐ │
│  │ [Badge: Státusz]                                │ │
│  │ Állás címe                                      │ │
│  │ Munkaadó neve • Jelentkezés: 2025.06.15         │ │
│  │ 💰 4000 Ft/óra  📅 2025.07.01-07.20            │ │
│  │                                                 │ │
│  │ [Részletek megtekintése]                        │ │
│  └─────────────────────────────────────────────────┘ │
│                                                       │
│  ┌─────────────────────────────────────────────────┐ │
│  │ [Badge: Elfogadva] ✅                           │ │
│  │ Bébiszitter állás                               │ │
│  │ Goldberger család • Jelentkezés: 2025.06.10     │ │
│  │ 💰 3500 Ft/óra  📅 Hétvégente                   │ │
│  │                                                 │ │
│  │ [Részletek] [Munkaadó értékelése] ⭐            │ │
│  └─────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────┘
```

### 6.3 Profil szerkesztés

**Ugyanaz mint az onboarding, de:**
- Minden adat előre kitöltve
- Inline editing vagy form mode
- "Változások mentése" gomb

**Profil állapot jelző:**
```
┌─────────────────────────────────────────────┐
│  Profil állapota:                           │
│  ✅ Validált  │  [Icon] 100% Teljes         │
│                                             │
│  Utolsó frissítés: 2025.12.20               │
└─────────────────────────────────────────────┘
```

---

## 7. User Flow: Munkaadó - Hirdetés feladása

### 7.1 Állás létrehozása (Multi-step form)

**Step 1: Alapadatok**
```
┌─────────────────────────────────────────────┐
│  Új állás hirdetése - 1/4                   │
│                                             │
│  Állás címe: *                              │
│  [____________________________]             │
│                                             │
│  Kategória: *                               │
│  [Dropdown: Válassz...]                     │
│                                             │
│  Típus: *                                   │
│  ○ Egyszeri                                 │
│  ○ Ismétlődő                                │
│  ○ Projektjellegű                           │
│                                             │
│  Helyszín:                                  │
│  [____________________________]             │
│  ☐ Távmunka lehetőség                       │
│                                             │
│  [Tovább]                                   │
└─────────────────────────────────────────────┘
```

**Step 2: Időzítés**
```
┌─────────────────────────────────────────────┐
│  Új állás hirdetése - 2/4                   │
│                                             │
│  Kezdés dátuma: *                           │
│  [Date picker]                              │
│                                             │
│  Befejezés dátuma:                          │
│  [Date picker]                              │
│                                             │
│  Időtartam:                                 │
│  [________] (pl. "2 óra", "3 nap")         │
│                                             │
│  ☐ Rugalmas időbeosztás                     │
│                                             │
│  [Vissza] [Tovább]                          │
└─────────────────────────────────────────────┘
```

**Step 3: Díjazás**
```
┌─────────────────────────────────────────────┐
│  Új állás hirdetése - 3/4                   │
│                                             │
│  Díjazás típusa: *                          │
│  ○ Óradíj                                   │
│  ○ Fix összeg                               │
│  ○ Napi díj                                 │
│                                             │
│  Összeg (HUF): *                            │
│  [________] Ft                              │
│                                             │
│  Fizetési mód:                              │
│  [Dropdown: Készpénz, Utalás, stb.]        │
│                                             │
│  [Vissza] [Tovább]                          │
└─────────────────────────────────────────────┘
```

**Step 4: Részletek és követelmények**
```
┌─────────────────────────────────────────────┐
│  Új állás hirdetése - 4/4                   │
│                                             │
│  Részletes leírás: *                        │
│  ┌─────────────────────────────────────┐   │
│  │ [Rich text editor]                  │   │
│  │                                     │   │
│  └─────────────────────────────────────┘   │
│                                             │
│  Szükséges madrihi készségek (MadrihSkill): │
│  [Multi-select: Csoportvezetés, stb...]     │
│                                             │
│  Nyelvtudás:                                │
│  [Multi-input: Magyar - B2, stb.]          │
│                                             │
│  Egyéb követelmények:                       │
│  [Text area]                                │
│                                             │
│  Láthatóság: *                              │
│  ○ Csak aktív madrihoknak (ingyenes)       │
│  ○ Minden madrihnak (később fizetős)       │
│                                             │
│  Kapcsolattartó:                            │
│  Név: [____________________]                │
│  Email: [____________________]              │
│  Telefon: [____________________]            │
│                                             │
│  [Vissza] [Előnézet] [Közzététel]          │
└─────────────────────────────────────────────┘
```

**Előnézet modal:**
- Úgy jelenik meg, ahogy a madrihok látni fogják
- [Szerkesztés] [Közzététel] gombok

**Success:**
```
✓ Hirdetés elküldve!
  Az adminisztrátorok hamarosan jóváhagyják.
  Email értesítést kapsz.
```

### 7.2 Munkaadó Dashboard

```
┌───────────────────────────────────────────────────────┐
│  Hirdetéseim                                          │
│                                                       │
│  [+ Új állás hirdetése]                               │
│                                                       │
│  Tabs: [Összes] [Aktív] [Várakozó] [Lezárt]          │
│                                                       │
│  ┌─────────────────────────────────────────────────┐ │
│  │ [Badge: Aktív] 🔵                               │ │
│  │ Táborvezető kerestetik                          │ │
│  │ Közzétéve: 2025.06.15 • Jelentkezések: 8       │ │
│  │                                                 │ │
│  │ [Szerkesztés] [Jelentkezők megtekintése (8)]    │ │
│  └─────────────────────────────────────────────────┘ │
│                                                       │
│  ┌─────────────────────────────────────────────────┐ │
│  │ [Badge: Várakozó] ⏳                            │ │
│  │ Bébiszitter hétvégente                          │ │
│  │ Elküldve: 2025.06.20 • Validálásra vár         │ │
│  │                                                 │ │
│  │ [Előnézet] [Törlés]                             │ │
│  └─────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────┘
```

### 7.3 Jelentkezők oldal

```
┌───────────────────────────────────────────────────────┐
│  [Vissza] Állás címe - Jelentkezők (8)                │
│                                                       │
│  Szűrés: [Dropdown: Státusz]  Rendezés: [Dropdown]   │
│                                                       │
│  ┌─────────────────────────────────────────────────┐ │
│  │ [Avatar]  Kovács Dávid                          │ │
│  │ [Badge: Aktív madrih] ⭐ 4.9 (12 értékelés)    │ │
│  │                                                 │ │
│  │ Képességek: Csoportvezetés, Játékvezetés       │ │
│  │ Tapasztalat: 3 év táborvezetés                 │ │
│  │                                                 │ │
│  │ Motivációs levél:                              │ │
│  │ "Szeretnék a csapatotokban dolgozni..."       │ │
│  │                                                 │ │
│  │ Jelentkezett: 2025.06.16                        │ │
│  │                                                 │ │
│  │ [Profil megtekintése] [Elfogadás] [Elutasítás]│ │
│  └─────────────────────────────────────────────────┘ │
│                                                       │
│  ┌─────────────────────────────────────────────────┐ │
│  │ [Avatar]  Nagy Anna                             │ │
│  │ [Badge: Képzős madrih] ⭐ Új tag               │ │
│  │ ...                                             │ │
│  └─────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────┘
```

**Megerősítés dialog (Elfogadás):**
```
┌─────────────────────────────────────────────┐
│  Jelentkezés elfogadása                     │
│                                             │
│  Biztosan elfogadod Kovács Dávid            │
│  jelentkezését?                             │
│                                             │
│  Email értesítést fog kapni.                │
│  Az állás automatikusan lezárul.            │
│                                             │
│  [Mégse] [Elfogadás]                        │
└─────────────────────────────────────────────┘
```

### 7.4 Értékelési űrlap

**Munka után (email linkből vagy dashboard-ról):**
```
┌─────────────────────────────────────────────┐
│  Értékeld Kovács Dávidot                    │
│                                             │
│  Állás: Táborvezető                         │
│                                             │
│  Értékelés: *                               │
│  ⭐⭐⭐⭐⭐ (klikkelhetők)                    │
│                                             │
│  Részletes értékelés (opcionális):          │
│  ┌─────────────────────────────────────┐   │
│  │ Hogy volt a munka? Mit tudnál      │   │
│  │ kiemelni a madrih munkájából?      │   │
│  └─────────────────────────────────────┘   │
│                                             │
│  Ajánlanád másoknak? *                      │
│  ○ Igen  ○ Nem                             │
│                                             │
│  ☐ Nyilvános értékelés (mások is láthatják)│
│                                             │
│  [Értékelés elküldése]                      │
└─────────────────────────────────────────────┘
```

---

## 8. Admin Dashboard

### 8.1 Admin főoldal

```
┌───────────────────────────────────────────────────────┐
│  Admin Dashboard                                      │
│                                                       │
│  ┌───────────┬───────────┬───────────┬───────────┐   │
│  │ 12 profil │ 5 állás   │ 250 user  │ 4.8 avg   │   │
│  │ várakozik │ várakozik │ összesen  │ értékelés │   │
│  └───────────┴───────────┴───────────┴───────────┘   │
│                                                       │
│  Legutóbbi tevékenységek:                            │
│  ┌─────────────────────────────────────────────────┐ │
│  │ 🟢 Kovács Dávid regisztrált (madrih) - 5 perce │ │
│  │ 🔵 Új állás vár validálásra - 1 órája          │ │
│  │ ✅ Táborvezetői állás jóváhagyva - 2 órája     │ │
│  └─────────────────────────────────────────────────┘ │
│                                                       │
│  Quick actions:                                      │
│  [Profilok validálása] [Állások validálása]          │
│  [Statisztikák]                                      │
└───────────────────────────────────────────────────────┘
```

### 8.2 Profil validáció

```
┌───────────────────────────────────────────────────────┐
│  Validálásra váró profilok (12)                       │
│                                                       │
│  ┌─────────────────────────────────────────────────┐ │
│  │ [Avatar]  Kovács Dávid                          │ │
│  │ Regisztrált: 2025.06.20                         │ │
│  │                                                 │ │
│  │ ✅ Profilkép: Van                               │ │
│  │ ✅ Képzés: 2020, Szarvas                        │ │
│  │ ✅ Aktív évek: 2021-2023, Somer Budapest       │ │
│  │ ✅ Képességek: 8 kiválasztva                    │ │
│  │ ✅ Nyelvek: Magyar (C2), English (B2)          │ │
│  │                                                 │ │
│  │ [Teljes profil megtekintése]                    │ │
│  │                                                 │ │
│  │ [Jóváhagyás ✓]  [Elutasítás ×]                 │ │
│  └─────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────┘
```

**Elutasítás dialog:**
```
┌─────────────────────────────────────────────┐
│  Profil elutasítása                         │
│                                             │
│  Indoklás: *                                │
│  ┌─────────────────────────────────────┐   │
│  │ Mi a probléma a profillal?         │   │
│  │ (pl. hiányos adatok, nem valós     │   │
│  │ képzési év, stb.)                  │   │
│  └─────────────────────────────────────┘   │
│                                             │
│  Email értesítés küldése az indokkal.       │
│                                             │
│  [Mégse] [Elutasítás]                       │
└─────────────────────────────────────────────┘
```

### 8.3 Állás validáció

Hasonló a profil validációhoz, de állás mezőket ellenőriz.

### 8.4 Statisztikák oldal

```
┌───────────────────────────────────────────────────────┐
│  Platform statisztikák                                │
│                                                       │
│  Időszak: [Last 30 days ▼]  [Export PDF]             │
│                                                       │
│  Felhasználók:                                        │
│  ┌───────────────────────────────────────────┐       │
│  │ [Line chart: Regisztrációk időben]        │       │
│  └───────────────────────────────────────────┘       │
│                                                       │
│  Madrihok státusz szerint:                            │
│  ┌─────────────────────────────────┐                 │
│  │ [Pie chart]                     │                 │
│  │ Aktív: 45%                      │                 │
│  │ Képzős: 20%                     │                 │
│  │ Veterán: 30%                    │                 │
│  │ Nem madrih: 5%                  │                 │
│  └─────────────────────────────────┘                 │
│                                                       │
│  Állások kategóriánként:                              │
│  ┌─────────────────────────────────┐                 │
│  │ [Bar chart]                     │                 │
│  └─────────────────────────────────┘                 │
│                                                       │
│  Sikeres matchek aránya: 68%                         │
│  [Progress bar]                                      │
└───────────────────────────────────────────────────────┘
```

---

## 9. Mobile Wireframes (Key screens)

### 9.1 Mobile Landing Page

```
┌─────────────────┐
│ [☰]     [Logo]  │
├─────────────────┤
│                 │
│  [Hero image]   │
│                 │
│  Találd meg a   │
│  következő      │
│  munkád         │
│  madrihként     │
│                 │
│  [Reg. gomb]    │
│  [Állás feladás]│
│                 │
├─────────────────┤
│  [Icon]         │
│  Madrihok       │
│  Találj munkát  │
│                 │
│  [Icon]         │
│  Munkaadók      │
│  Találj embert  │
│                 │
│  [Icon]         │
│  Közösség       │
│  Erősítsd meg   │
├─────────────────┤
│  Legfrissebb    │
│  állások:       │
│                 │
│  [Állás kártya] │
│  [Állás kártya] │
│                 │
│  [Összes]       │
└─────────────────┘
```

### 9.2 Mobile Job Listing

```
┌─────────────────┐
│ [<] Állások     │
├─────────────────┤
│ [Szűrő gomb 🔽]│
│ [Search 🔍]     │
├─────────────────┤
│                 │
│ ┌─────────────┐ │
│ │[Badge: Cat] │ │
│ │Állás cím    │ │
│ │Goldberger   │ │
│ │💰 3500 Ft/h │ │
│ │📍 Budapest  │ │
│ │[Részletek]  │ │
│ └─────────────┘ │
│                 │
│ ┌─────────────┐ │
│ │[Badge: Cat] │ │
│ │...          │ │
│ └─────────────┘ │
│                 │
│ [Load more]     │
└─────────────────┘
```

### 9.3 Mobile Madrih Dashboard

```
┌─────────────────┐
│ Üdv, Dávid! 👋  │
├─────────────────┤
│ ┌───┬───┬───┐   │
│ │12 │ 3 │4.8│   │
│ │App│Vie│Rat│   │
│ └───┴───┴───┘   │
│                 │
│ ⚠️ Validálásra  │
│   vár          │
│                 │
│ Neked:          │
│ ┌─────────────┐ │
│ │[Állás 1]    │ │
│ └─────────────┘ │
│ ┌─────────────┐ │
│ │[Állás 2]    │ │
│ └─────────────┘ │
│                 │
│ [Összes állás]  │
└─────────────────┘
│ [Nav: 🏠📋👤⚙️] │
└─────────────────┘
```

**Bottom Navigation:**
- 🏠 Dashboard
- 📋 Jelentkezések
- 👤 Profil
- ⚙️ Beállítások

---

## 10. Interaction Patterns

### 10.1 Loading States

**Skeleton screens:**
- Lista betöltésekor placeholder kártyák animációval
- Részletes oldal betöltésekor skeleton komponensek

**Spinners:**
- Gomb action-ökre (Submit, Save)
- Inline loading kis elemekhez

### 10.2 Empty States

**Nincs eredmény:**
```
┌─────────────────────────────────────┐
│         [Illusztráció]              │
│                                     │
│   Nincs találat a szűrésednek       │
│   megfelelő állás                   │
│                                     │
│   [Szűrők törlése]                  │
└─────────────────────────────────────┘
```

**Nincs jelentkezés még:**
```
┌─────────────────────────────────────┐
│         [Icon]                      │
│                                     │
│   Még nem jelentkeztél állásra      │
│                                     │
│   [Állások böngészése]              │
└─────────────────────────────────────┘
```

### 10.3 Error States

**Form validation errors:**
- Inline, piros szegély
- Error message az input alatt

**API error toast:**
```
┌─────────────────────────────────────┐
│ ❌ Hiba történt                     │
│    Nem sikerült menteni. Próbáld    │
│    újra később.                     │
│    [Dismiss ×]                      │
└─────────────────────────────────────┘
```

### 10.4 Success Feedback

**Toast notifications:**
- Top-right corner (desktop)
- Bottom (mobile)
- Auto-dismiss 5 sec után

**Confetti animation:**
- Profil jóváhagyáskor
- Elfogadott jelentkezéskor

---

**Dokumentum vége**
