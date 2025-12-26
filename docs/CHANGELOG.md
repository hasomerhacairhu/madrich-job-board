# Changelog
## Madrih Job Board Platform

**Verzió:** 1.5  
**Dátum:** 2025-12-25

---

## [1.5] - 2025-12-25

### Authentication simplification

**Clerk removal - Migrated to Strapi Users & Permissions:**
- ✅ **Decision:** Removed Clerk external authentication service
- ✅ **Rationale:**
  - Cost savings: $0 vs $25+/month (Clerk Pro required for production)
  - No vendor lock-in: All user data in own database
  - Data sovereignty: No external service sync needed
  - Native OAuth support: Google, Facebook built into Strapi
  - Full customization: Complete control over auth flow
  - Simplified deployment: One service instead of two
- ✅ **Migrated to Strapi Users & Permissions Plugin:**
  - Native JWT token management (access + refresh tokens)
  - OAuth providers: Google, Facebook (configured in Strapi)
  - Role-based access control (RBAC): Public, Madrih, Employer, Dual, Admin
  - Email confirmation flow
  - Password reset with secure tokens
  - Bcrypt password hashing
- ✅ **Technical changes:**
  - User model: Replaced `clerkId` with `username`, `password`, `confirmed`, `blocked`
  - Authentication endpoints: POST /api/auth/local, /api/connect/google, /api/connect/facebook
  - API client: JWT from localStorage with Axios interceptor
  - Removed webhook sync endpoints
  - Environment variables: OAuth credentials instead of Clerk keys

### Rendszer rugalmasság és nemzetköziesítés

**Kettős szerep (Dual Role):**
- ✅ **Profil aktiválás beállításokban:**
  - Felhasználó létrehozhat mind madrih, mind munkaadói profilt
  - "Madrih funkciók bekapcsolása" gomb (ha még nincs madrih profil)
  - "Munkaadói funkciók bekapcsolása" gomb (ha még nincs employer profil)
  - Végigvezetés az onboarding folyamaton (mint regisztrációkor)
- ✅ **Beállítások fülek (dinamikus):**
  - "Felhasználó" fül: Email, jelszó, nyelv, értesítési preferenciák (mindig látható)
  - "Madrih" fül: Státusz, álláskeresői státusz (csak ha van madrih profil)
  - "Munkaadó" fül: Előfizetés, munkaadói szint (csak ha van employer profil)
- ✅ **Role Switcher:** Header-ben szerepváltás a két profil között
  - Külön dashboard és navigáció mindkét szerephez
  - Email értesítések külön kezelése
  - Egyszerű váltás kattintással
- ✅ **Implementáció:** Egy Strapi account, opcionálisan két különálló profil (Madrih + Employer)

**Hirdetés életciklus és újraindítás:**
- ✅ **Konfigurálható láthatósági idő:**
  - Hirdetés N napig látható (munkaadói szint szerint, alapértelmezett: 30 nap)
  - Partner és kedvezményes munkaadók hosszabb időszakot kaphatnak
- ✅ **Automatikus lejárat:**
  - N nap után automatikusan archiválódik
  - Email értesítés 3 nappal a lejárat előtt
- ✅ **Újraindítási rendszer:**
  - Maximum M újraindítás lehetséges (munkaadói szint szerint, alapértelmezett: 3 alkalom)
  - Újraindításkor hirdetés újra N napig látható
  - Újraindítások számának nyilvántartása (pl. "Még 2 újraindítás lehetséges")
  - Opcionális szerkesztés újraindítás előtt
- ✅ **Végleges archiválás:**
  - M. újraindítás után véglegesen archiválódik
  - Új hirdetés feladása szükséges
- ✅ **Dashboard megjelenés:**
  - Aktív hirdetések: Lejárati dátummal (pl. "Még 15 nap")
  - Lejárt hirdetések: "Újraindítás" gomb + hátralévő újraindítások száma
  - Archivált hirdetések: "Archivált" státusz

**Admin-szerkeszthető kategóriák és enumok:**
- ✅ **Minden dropdown érték konfigurálható:**
  - Munka kategóriák (Táborvezetés, Rendezvényszervezés, stb.)
  - Képzés helye (Somer, MAROM, MAOIH, stb.)
  - Skill library (Programtervezés, Csapatépítés, stb.)
  - Nyelvek (Magyar, Angol, Héber, stb.)
  - Régiók (Budapest, Nyugat-Magyarország, stb.)
  - Díjazás típusok, munka típusok
- ✅ **Enum externalizáció:**
  - Külön Configuration content type Strapiban
  - Minden enum érték lokalizálható (fordítások minden aktív nyelvhez)
  - CRUD műveletek: hozzáadás, szerkesztés, törlés, sorrend változtatás
  - Aktív/Inaktív státusz kezelés
  - Törlés védelme (ha használatban van, csak inaktiválni lehet)
- ✅ **Admin felület:**
  - "Kategóriák kezelése" menüpont
  - Enum típus választása
  - Vizuális szerkesztő drag-and-drop sorrend állításhoz

**Teljes nemzetköziesítés (Unlimited i18n):**
- ✅ **Korlátlan nyelvi támogatás:**
  - Platform bármennyi nyelvre bővíthető
  - MVP nyelvek: Magyar (hu) és angol (en)
  - Admin bármikor hozzáadhat új nyelveket
- ✅ **Best practices implementálás:**
  - Minden szöveg kulcs alapú (`"profile.title": "Profil"`)
  - Dátum/idő/szám formázás locale szerint
  - Pluralizáció támogatása (i18next)
  - RTL nyelvek előkészítése (későbbi fázis)
  - Fallback angol nyelvre, ha fordítás hiányzik
- ✅ **Admin nyelvi kezelés:**
  - Új nyelv hozzáadása (kód, név)
  - Nyelvi fájlok feltöltése/szerkesztése admin felületen
  - Aktív/Inaktív státusz (csak aktív nyelvek jelennek meg)
- ✅ **Frontend:**
  - react-i18next könyvtár
  - JSON nyelvi fájlok (`/src/i18n/locales/{lang}.json`)
  - Nyelvi választó a header-ben
  - localStorage tárolás
- ✅ **Backend:**
  - Strapi i18n plugin (minden content type lokalizálható)
  - API endpoint minden nyelvhez

**Madrih profil módosítások:**
- ✅ **További v1.5 fejlesztések:**

- ✅ **Születési dátum mező:**
  - Születési dátum kötelező mező a madrih profilban
  - Kor automatikusan számított mező (dateOfBirth alapján)
  
- ✅ **i18n kompatibilis adatstruktúra:**
  - Minden enum translation key alapú (angol alapnyelv)
  - Két külön skill típus:
    - **MadrihSkill**: Madrihi készségek, fix lista (20-40 elem) icon, order mezőkkel
    - **CivilSkill**: Civil képességek, széles lista (csak slug + translationKey)
  - **JSON array tárolás**: MariaDB JSON támogatással slug tömbök (nincs join table)
    - Madrih.strengths: `["group-leadership", "camp-leadership"]`
    - Madrih.civilSkills: `["microsoft-office", "photoshop"]`
    - JobListing.requiredSkills: `["group-leadership"]`
  - Előre definiált skill-ek: statikus i18n fájlokban
  - Admin új skill-eket adhat hozzá a rendszerhez
  - Frontend: react-i18next + statikus translation fájlok

- ✅ **Fejlesztési infrastruktúra dokumentálva:**
  - Seed adatok: Interaktív seeder script (inquirer prompt-okkal)
  - Tesztelés: Unit (Jest), Integration (Supertest), E2E (Playwright/Cypress)
  - Lokális környezet: Docker Compose (MariaDB + Strapi + Next.js + Maildev)
  - Hot reload fejlesztéshez, test coverage minimum 80%

- ✅ **Availability mező eltávolítva:**
  - Heti elérhetőség (Hétfő-Vasárnap checkboxok) törlésre került
  - Nem volt értelmes a platform kontextusában

**Ideiglenes veterán automatikus váltás:**
- ✅ **2 hónapos időzítés:**
  - Ha madrih ideiglenes veterán státuszú 2 hónapig (alapértelmezett)
  - Automatikusan véglegesen "Veterán" státuszra vált
  - Admin konfigurálhatja az időtartamot (Platform beállítások)
  - Email értesítés a státuszváltásról

**Admin konfigurálható beállítások bővítése:**
- ✅ **Hirdetés életciklus (munkaadói szintenként):**
  - Láthatósági idő (napokban) - alapértelmezett: 30
  - Maximális újraindítások száma - alapértelmezett: 3
- ✅ **Ideiglenes veterán timeout:**
  - Alapértelmezett: 2 hónap
  - Admin állítható

**Dokumentáció frissítések:**
- ✅ **PRD.md:** 
  - Section 1.2: Dual role célcsoport hozzáadva
  - Section 2.1: Temp veteran 2-month auto-transition
  - Section 3.4: Új "Munkaadói profil létrehozása" szekció (dual role)
  - Section 3.5: Hirdetés életciklus és újraindítás dokumentálva
  - Section 3.7.6: Platform beállítások massively expanded
  - Section 11.2: Full i18n architecture (unlimited languages)
  - Section 11.3: NEW - Enum externalization documentation
- ✅ **CHANGELOG.md:** v1.5 entry dokumentálva

---

## [1.4] - 2025-12-24

### Új üzleti modell és fizetési funkciók

**Madrih funkciók:**
- ✅ **Álláskeresői státusz:** Madrih be/ki kapcsolhatja, hogy éppen állást keres-e
  - Ha kikapcsolva, nem kap email értesítéseket új állásokról
  - Profil továbbra is látható a munkaadók számára
  - Profilbeállításokban kapcsolható
- ✅ **Konfigurálható jelentkezési limitek:** Admin állítja státuszonként (nem hardkódolt)

**Hirdetés feladás és fizetési folyamat:**
- ✅ **Hirdetés láthatóság:**
  - Alap (ingyenes): Csak aktív madrihok látják
  - Kiterjesztett (fizetős): Minden madrih látja
- ✅ **Hirdetés kiegészítők (fizetős):**
  - Email értesítő küldése álláskeresőknek
  - Elsőbbségi megjelenés (kiemelt pozíció)
  - Adomány a Somer működéséhez
- ✅ **Kosár és checkout folyamat:**
  - Kiegészítők kiválasztása
  - Ár számítása munkaadói szint szerint
  - Összesített kedvezmény (alap: 20%)
  - Stripe fizetés integráció
- ✅ **Email értesítések:** Ha a kiegészítő aktív, azonnal email megy az álláskeresőknek

**Munkaadói szintek és előfizetés:**
- ✅ **Alap (ingyenes):** Alap láthatóságú hirdetések, minden kiegészítőért fizetés
- ✅ **Előfizető (Plus) - havi előfizetés:**
  - Korlátlan hirdetés kiterjesztett láthatósággal
  - Hozzáférés a madrih galériához (böngészés, szűrés)
  - Email értesítő és adomány ingyenes
  - Elsőbbségi megjelenésért továbbra is fizetni kell
  - Lemondás a profil beállításokban
- ✅ **Partner:** Egyedi megállapodás, nonprofit szervezetek
- ✅ **Kedvezményes:** Egyedi megállapodás, közösségi szervezetek

**Admin konfigurálható beállítások:**
- ✅ **Jelentkezési limitek:** Státuszonként konfigurálható (még nem madrih, képzős, aktív, veterán)
- ✅ **Hirdetés kiegészítők árazása:** Munkaadói szintenként (Alap/Előfizető/Partner/Kedvezményes)
- ✅ **Összesített kedvezmény %:** Ha minden kiegészítőt kiválasztanak
- ✅ **Előfizetési árak:** Előfizető (Plus) havi díj, Partner és Kedvezményes egyedi kedvezmények
- ✅ **Egyéb beállítások:** Lejárati időszakok, email időzítések

**Dokumentáció frissítések:**
- ✅ **PRD.md:** Teljes üzleti modell átdolgozás, fizetési folyamat, admin beállítások
- ✅ **6. szakasz:** Munkaadói szintek, hirdetési árazás, előfizetések részletezve

### Pricing táblázat

| Kiegészítő | Alap | Előfizető | Partner | Kedvezményes |
|------------|------|-----------|---------|--------------|
| Kiterjesztett láthatóság | 5000 Ft | INGYENES | Admin állítja | Admin állítja |
| Email értesítő | 2000 Ft | INGYENES | Admin állítja | Admin állítja |
| Elsőbbségi megjelenés | 8000 Ft | 8000 Ft | Admin állítja | Admin állítja |

---

## [1.3] - 2025-12-24

### Interjú válaszok feldolgozása

**Dokumentáció frissítések:**

#### PRD.md (v1.0 → v1.1)
- ✅ **Képességek**: Megjegyzés hozzáadva - tapasztalati szint nem szükséges, aktívan töltött évek határozzák meg
- ✅ **Madrih galéria**: Régió szerinti szűrés (Budapest, Nyugat-Mo., Kelet-Mo., Dél-Mo., Észak-Mo.)
- ✅ **Földrajzi jellemzők**: Országos platform, Budapest dominál, "körzetem" funkció későbbi fázisban
- ✅ **Díjazás**: Ajánlott óradíj útmutató 3000-5000 Ft/óra (nem kötelező)
- ✅ **Állásböngészés**: Régió szűrés hozzáadva
- ✅ **Munka típusok**: Pontosítva (Egyszeri, Ismétlődő, Projekt) + megjegyzés MVP kezelésről
- ✅ **Admin validáció**: Validációs szempontok részletezve (közepes szigorúság)
- ✅ **GDPR**: DPO (Bedő Márton), jogi tanácsadó (Somer jogásza), cookie consent, adatmegőrzési időszakok
- ✅ **Technikai döntések**: Azure + Cloudflare hosting, i18n (magyar + angol), külön nyelvi fájlok
- ✅ **Nyitott kérdések**: Megválaszolt kérdések eltávolítva, átszerkesztve

#### TECHNICAL_ARCHITECTURE.md (v1.0 → v1.1)
- ✅ **Internationalization**: react-i18next hozzáadva a tech stackhez
- ✅ **Projekt struktúra**: `i18n/` mappa hozzáadva
  - `locales/hu/` - Magyar fordítások (common, auth, jobs, profile)
  - `locales/en/` - Angol fordítások
  - `config.ts` - i18n konfiguráció
- ✅ **Nyelvi fájlok**: Struktúra dokumentálva, feature szerint csoportosítva

#### INTERVIEW_QUESTIONS.md (v1.0 → v1.1)
- ✅ **Megválaszolt kérdések eltávolítva** (12 témakör)
- ✅ **Csak nyitott kérdések maradtak** (10 kérdés):
  - Központi nyilvántartás létezik-e?
  - Státusz igazolási dokumentáció
  - Értesítési preferenciák MVP-ben?
  - Munka kategóriák véglegesítése
  - Értékelések megőrzési ideje
  - Admin riportok gyakorisága
  - Launch event tervek
  - Beta tesztelők listája
  - Brand guideline
  - Domain név végleges?

#### Új dokumentum
- ✅ **SUMMARY_OF_CHANGES.md**: Részletes összefoglaló az interjú feldolgozásról

### Megválaszolt kérdések (interjúból)

1. ✅ **Aktív státusz validáció**: Admin személyesen, félévente megújítás
2. ✅ **Kommunikáció**: Email MVP-ben, chat később
3. ✅ **Értesítések**: Teljes stratégia elkészült (40+ típus)
4. ✅ **Lokáció**: Országos, Budapest dominál, régió szerinti szűrés
5. ✅ **Díjazás**: Ajánlott 3000-5000 Ft/óra, pontos összeg megjelenik
6. ✅ **Képességek**: Nincs tapasztalati szint
7. ✅ **Értékelések**: Nyilvánosak, kölcsönös post-MVP
8. ✅ **Admin validáció**: Közepes szigorúság
9. ✅ **GDPR**: DPO, jogi tanácsadó, cookie consent
10. ✅ **Marketing**: Somer Facebook, Instagram, Email, offline
11. ✅ **Hosting**: Azure + Cloudflare (NGO kredit)
12. ✅ **Multilingual**: Magyar + angol, külön fájlok

### TODO - Későbbi frissítések
- [ ] DATA_MODEL_API.md: `region` mező hozzáadása Madrih és JobListing modellhez
- [ ] DATA_MODEL_API.md: Skill level eltávolítása
- [ ] Munka kategóriák enum frissítése (stakeholder válasz után)

---

## [1.2] - 2025-12-24

### Infrastruktúra váltás - Azure + Cloudflare

**Költségoptimalizálás:**
- Teljes infrastruktúra áttérés **Azure** és **Cloudflare** szolgáltatásokra
- Cél: **Költségmentes/kedvezményes üzemeltetés** Azure kredittel (2000 USD/év)
- MVP költség: **$0-18/hó** (Azure kreditből fedezve)

#### Változások:

**Frontend hosting:**
- ❌ Vercel
- ✅ **Cloudflare Pages** (ingyenes, unlimited bandwidth, 500 builds/hó)

**Backend hosting:**
- ❌ Railway / Render
- ✅ **Azure App Service** (Free tier → B1 tier, Azure kreditből fedezve)

**Database:**
- ❌ Railway PostgreSQL / Neon
- ✅ **Azure PostgreSQL Flexible Server** (B1ms Free tier 12 hó, Azure kredit)
  - 750 óra/hónap ingyenes
  - 32 GB storage ingyenes
  - Automated backups

**File Storage (képek):**
- ❌ Cloudinary
- ✅ **Cloudflare Images** (100,000 kép/hó ingyenes, Galileo program)
  - Automatic optimization (WebP, AVIF)
  - Global CDN delivery

**Email szolgáltatás:**
- ❌ Resend / SendGrid
- ✅ **Azure Communication Services - Email** (500 email/hó ingyenes, Azure kredit)
  - Custom domain support
  - Delivery tracking

**Monitoring:**
- ✅ **Azure Application Insights** (5 GB/hó ingyenes)
- ✅ **Cloudflare Analytics** (ingyenes)

#### Dokumentáció frissítések:

- **TECHNICAL_ARCHITECTURE.md**:
  - 5.1-5.6 szekciók: Teljes infrastruktúra átdolgozva
  - Deployment útmutató (Azure CLI, GitHub Actions)
  - Költségbecslés táblázat
  - CI/CD pipeline konfigurációk
  
- **AI_AGENT_PROMPT.md**:
  - Infrastructure szekció frissítve
  - Költségkeret és Azure kredit dokumentálva
  
- **DEVELOPMENT_ROADMAP.md**:
  - External services frissítve
  - Költségbecslés átdolgozva (~$19k fejlesztés + $0-18/hó infra)
  - Cloudflare és Azure setupok

#### Költségmegtakarítás:

| Eredeti (Vercel/Railway) | Új (Azure/Cloudflare) | Megtakarítás |
|--------------------------|----------------------|--------------|
| $5-85/hó | $0-18/hó | **$60-1020/év** |
| Nincs kredit | 2000 USD Azure kredit | **+2000 USD/év** |

**Összesen:** ~$1000-3000/év megtakarítás + 2000 USD Azure kredit

---

## [1.1] - 2025-12-24

### Hozzáadva
- **Facebook OAuth integráció** a Google mellé
- **Kölcsönös értékelési rendszer**: Madrihok is értékelhetik a munkaadókat
- **Jelentkezési limitek** státusz szerint:
  - Még nem madrih: 1 aktív jelentkezés
  - Képzős: 3 aktív jelentkezés
  - Aktív: korlátlan
  - Veterán/Veterán ideiglenes: 3 aktív jelentkezés
- **Részletes értesítési stratégia** best practices alapján (50+ értesítési típus)
- **Admin riportok és statisztikák** (napi/heti/havi/valós idejű)
- **Kapcsolati adatok védelme**: csak kiválasztott jelöltek kapják meg
- **Automatikus státusz lejárat**: 6 hónaponként aktív madrihoknak
- **Értékelési emlékeztetők**: +1, +4, +8 nap után automatikus emailek

### Módosítva
- **Hirdetés típusok**: ONE_TIME/RECURRING/PROJECT → OCCASIONAL/PERMANENT (egyszerűsítve)
- **Hirdetés kategóriák**: TODO jelzéssel, véglegesítésre vár
- **Madrih státusz hitelesítés**: Admin személyesen hitelesíti, részletes folyamat
- **Hirdetés validáció**: Automatikus megjelenítés + napi admin összefoglaló
- **positionsAvailable mező**: Hirdetésekben megadható, hány embert keresnek
- **Employer modell**: averageRating mező hozzáadva (madrihok értékelései)
- **Rating modell**: RaterType (employer/madrih) támogatása

### Dokumentáció frissítések
- **PRD.md**: 
  - 3.8 szekció: Kommunikációs értesítések (teljes stratégia)
  - Aktív státusz hitelesítési folyamat
  - Jelentkezési limitek
  - Kiválasztási folyamat részletezése
  - Kölcsönös értékelés
  - Admin riportok
- **DATA_MODEL_API.md**:
  - Application limitek logika
  - Rating modell átdolgozva (kölcsönös értékelés)
  - JobListing: positionsAvailable, kategória TODO
  - JobType enum egyszerűsítve
  - Kapcsolati adatok API endpoint
- **TECHNICAL_ARCHITECTURE.md**:
  - Facebook OAuth hozzáadva
- **AI_AGENT_PROMPT.md**:
  - 6. szekció: Critical Business Logic Rules
  - OAuth providers frissítve
- **INTERVIEW_QUESTIONS.md**: Létrehozva stakeholder kérdésekkel

### Technikai változások
- Értékelési emlékeztető cronjob implementációs terv
- Státusz lejárat cronjob implementációs terv
- Kapcsolati adatok API endpoint biztonsági logika

---

## [1.0] - 2025-12-24

### Kezdeti verzió
- Teljes dokumentációs csomag létrehozva
- PRD, Technical Architecture, Data Model & API, User Flows, AI Agent Prompt
- MVP funkciók specifikálva
- 7 dokumentum elkészítve

---

**Készítette:** AI Agent  
**Projekt:** x:\_DEV\madrich-job-board\
