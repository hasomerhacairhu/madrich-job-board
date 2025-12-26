# Product Requirements Document (PRD)
## Madrih Job Board Platform

**Verzió:** 1.5  
**Dátum:** 2025-12-25  
**Státusz:** Draft  
**Tulajdonos:** Hasomer Hacair

---

## 1. Executive Summary

### 1.1 Termék áttekintés
A Madrih Job Board egy webalapú platform, amely összeköti a képzett ifjúsági vezetőket (madrihokat) alkalmi munkalehetőségekkel, elsősorban a zsidó közösségen belül. A platform célja az önkéntesség ösztönzése, a közösségi felelősségvállalás erősítése, és a Hasomer Hacair láthatóságának növelése.

### 1.2 Célközönség
- **Elsődleges:** Aktív madrihok (ifjúsági vezetők)
- **Másodlagos:** Képzős madrihok, veterán madrihok
- **Harmadlagos:** Még nem madrih fiatalok
- **Munkaadók:** Magánszemélyek, szervezetek, vállalkozások
- **Dual role:** Madrihok akik munkaadóként is szerepelnek, és munkaadók akik madrihként is részt vesznek

### 1.3 Üzleti célok
1. Növelni a társadalmi felelősségvállalás érzetét a zsidó fiatalságban
2. Ösztönözni az önkénteskedést a madrihok körében
3. Megkönnyíteni jól fizető alkalmi munkák találását madrihok számára
4. Növelni a Somer befolyását és megjelenését
5. Gyors, egyszerűen használható platform létrehozása

---

## 2. Felhasználói személyiségek (Personas)

### 2.1 Madrih/Munkakereső
**Demográfia:**
- Kor: 16-25 év
- Végzettség: Középiskolás vagy egyetemista
- Foglalkozás: Diák + alkalmi munkás

**Motivációk:**
- Pénzkeresés a tudásával
- Közösségi elkötelezettség
- Tapasztalatszerzés
- Hálózatépítés

**Fájdalompontok:**
- Nehéz alkalmi munkát találni
- A madrihi tapasztalat nem értékelődik a piacon
- Kevés rálátás a lehetőségekre

**Madrih státuszok:**
1. **Még nem madrih**: Érdeklődik, de nincs képzettsége
2. **Képzős**: Képzésen vesz részt, nincs gyakorlata
3. **Aktív**: Aktív önkéntes egy szervezetnél
4. **Veterán (ideiglenes)**: Hitelesítésre vár
5. **Veterán**: Volt madrih, már nem aktív

**Aktív státusz hitelesités:**
- **Hitelesítő:** Adminisztrátor személyesen ellenőrzi
- **Folyamat:** Admin kapcsolatot vesz fel a madrihhal vagy a foglalkoztató szervezettel
- **Lejárat:** Félévente automatikus státusz elvétel
- **Értesítés:** 2 héttel lejárat előtt email figyelmeztetés
- **Lejárat esetén:** Automatikusan "Veterán (ideiglenes)" státuszba kerül
- **Ideiglenes veterán automatizmus:** Ha 2 hónapig nem újítja meg, automatikusan "Veterán" státuszba kerül véglegesen
- **Megújítás:** Személyes kapcsolatfelvétel az adminisztrátorral szükséges

### 2.2 Munkaadó
**Típusok:**
- **Alkalmi munkaadó**: Magánszemély (pl. szülő bébiszittert keres)
- **Rendszeres munkaadó**: Szervezet, vállalkozás, rendezvényszervező

**Motivációk:**
- Megbízható munkaerő találása
- Közösségi értékeket valló emberek
- Gyors toborzás

**Fájdalompontok:**
- Nehéz minőségi munkaerőt találni rövid távra
- Bizalmatlanság ismeretlen munkavállalókkal szemben
- Időigényes toborzási folyamat

### 2.3 Adminisztrátor
**Felelősségek:**
- Platform moderáció
- Profilok validálása
- Hirdetések ellenőrzése
- Manuális matching szükség esetén
- Riportok készítése

**Motivációk:**
- Közösség szolgálata
- Platform minőségének megőrzése
- Somer missziójának támogatása

---

## 3. MVP Funkciók

### 3.1 Autentikáció és regisztráció (Strapi Users & Permissions)
**User Stories:**
- **US-001**: Mint munkaadó, szeretnék email címmel regisztrálni
- **US-002**: Mint madrih, szeretnék social login-nal (Google, Facebook) regisztrálni
- **US-003**: Mint felhasználó, szeretnék biztonságosan bejelentkezni

**Követelmények:**
- Email/jelszó autentikáció
- Google OAuth integráció
- Facebook OAuth integráció
- Jelszó visszaállítás
- Email verifikáció
- Szerepkör-alapú hozzáférés (RBAC)

### 3.2 Madrih profil létrehozása
**User Stories:**
- **US-010**: Mint új madrih, szeretnék lépésről-lépésre végigvezetést a profil kitöltéséhez
- **US-011**: Mint madrih, szeretném megadni a képzési adataimat
- **US-012**: Mint madrih, szeretnék feltölteni egy profilképet
- **US-013**: Mint madrih, szeretném kiválasztani az erősségeimet egy listából

**Jelentkezési limitek státusz szerint:**
- **Még nem madrih**: 1 aktív jelentkezés egyszerre (admin konfigurálható)
- **Képzős**: 3 aktív jelentkezés egyszerre (admin konfigurálható)
- **Aktív**: Korlátlan aktív jelentkezés (admin konfigurálható)
- **Veterán (ideiglenes)**: 3 aktív jelentkezés egyszerre (admin konfigurálható)
- **Veterán**: 3 aktív jelentkezés egyszerre (admin konfigurálható)

**Megjegyzés:** Az admin a platform beállításokban tudja módosítani a limiteket státuszonként.

**Profil mezők:**
1. **Alapadatok:**
   - Teljes név
   - Email (Strapi user)
   - Születési dátum (kötelező)
   - Kor (automatikusan számított)
   - Telefonszám
   - Profilkép
   - Rövid bemutatkozás (bio)

2. **Madrihi háttér:**
   - Képzés éve
   - Képzés helye (dropdown: Szarvas, Somer, Hánoár, Sáhár, Egyéb)
   - Aktív madrihi évek (szervezet, időszak: tól-ig vagy tól-mai napig)
   - Madrih státusz (automatikusan számított)

3. **Képességek:**
   - **Madrihi készségek** (strengths - multi-select, MadrihSkill listából):
     - Fix lista 20-40 elemmel (csoportvezetés, programszervezés, táborvezetés, stb.)
     - Lásd részletek: DATA_MODEL_API.md
   - **Megjegyzés:** Tapasztalati szint nem szükséges - az aktívan töltött évek határozzák meg a tapasztalatot
   
4. **Szakmai kompetenciák:**
   - **Civil képességek** (civilSkills - multi-select, CivilSkill listából):
     - Széles lista (szoftver, programozás, tanulmányok, szakmák, technikai, nyelvek)
     - Lásd részletek: DATA_MODEL_API.md
   - Beszélt nyelvek (nyelv + szint: A1-C2)

5. **Álláskeresői státusz:**
   - **Aktívan állást keres** (default: igen)
   - Ha ki van kapcsolva, nem kap email értesítést új állásokról
   - A profil továbbra is látható a munkaadók számára
   - A madrih profil beállításokban bármikor ki/be kapcsolhatja

**Megjegyzés:** Az "Elérhetőség" (heti elérhetőség, preferált munkaidő) mező eltávolítva - nem releváns a madrih profil számára.

**Folyamat:**
- Többlépcsős onboarding wizard
- Profil nem lesz "éles" amíg nincs kész
- Progress bar a kitöltés állapotáról
- Admin validáció szükséges az aktiváláshoz

### 3.3 Madrih galéria
**User Stories:**
- **US-020**: Mint munkaadó, szeretném böngészni az elérhető madrihokat
- **US-021**: Mint munkaadó, szeretnék szűrni képességek szerint
- **US-022**: Mint munkaadó, szeretnék megtekinteni egy madrih részletes profilját

**Funkciók:**
- Kártyás layout (grid view)
- Szűrési opciók:
  - Státusz (aktív, képzős, veterán)
  - Képességek
  - Nyelvek
  - Régió (Budapest, Nyugat-Magyarország, Kelet-Magyarország, Dél-Magyarország, Észak-Magyarország)
  - Értékelés
- Keresés név vagy kulcsszó alapján
- Rendezés: relevancia, értékelés, regisztráció dátuma
- Profil részletes nézet modal-ban vagy külön oldalon

**Földrajzi jellemzők:**
- Platform országos, de Budapest dominál
- Régió szerinti szűrés támogatott
- "Körzetem" funkció későbbi fázisban (10 km sugarú keresés)

### 3.4 Munkaadói profil létrehozása
**User Stories:**
- **US-025**: Mint új munkaadó, szeretnék regisztrálni és profilt létrehozni
- **US-026**: Mint madrih, szeretnék munkaadói profilt is létrehozni (dual role)
- **US-027**: Mint munkaadó, szeretnék madrih profilt is létrehozni (dual role)

**Profil mezők:**
1. **Típus választás:**
   - Magánszemély
   - Szervezet/Nonprofit
   - Vállalkozás

2. **Alapadatok:**
   - Kapcsolattartó neve (kötelező)
   - Email (Strapi user)
   - Telefonszám
   - Cégnév/Szervezet név (ha nem magánszemély)
   - Rövid bemutatkozás
   - Weboldal (opcionális)
   - Logó (opcionális)

3. **Cím (opcionális):**
   - Ország
   - Város
   - Irányítószám
   - Utca

**Dual Role (Kettős szerep):**
- **Profil aktiválás:** Felhasználó a Beállításokban aktiválhatja a második profilt
  - "Madrih funkciók bekapcsolása" gomb (ha még nincs madrih profil)
  - "Munkaadói funkciók bekapcsolása" gomb (ha még nincs employer profil)
- **Onboarding:** Végigvezetés a profil kitöltésén (mint regisztrációkor)
- **Beállítások fülek:**
  - "Felhasználó" fül: Email, jelszó, nyelv, értesítési preferenciák
  - "Madrih" fül: Megjelenik ha van madrih profil (státusz, álláskeresői státusz)
  - "Munkaadó" fül: Megjelenik ha van employer profil (előfizetés, munkaadói szint)
- **Role Switcher:** Header-ben szerepváltás a két profil között (dropdown vagy toggle)
- **Navigation:** Szereptől függően más menü és dashboard
- **Email értesítések:** Külön kezelés mindkét szerephez
- **Implementáció:** Egy Strapi user account, opcionálisan két különálló profil (Madrih + Employer)

**Folyamat:**
- Egyszerű regisztrációs űrlap
- Validáció: email, telefonszám, kapcsolattartó név kötelező
- Admin validáció (könnyebb mint madrih profilnál)
- Munkaadói szint alapértelmezetten "Alap"

### 3.5 Állás feladása
**User Stories:**
- **US-030**: Mint munkaadó, szeretnék hirdetést feladni
- **US-031**: Mint munkaadó, szeretném megadni, hogy csak aktív madrihoknak szól-e
- **US-032**: Mint munkaadó, szeretném látni a hirdetésem státuszát

**Hirdetés mezők:**
1. **Alapadatok:**
   - Munkakör címe
   - Részletes leírás
   - Kategória (dropdown):
     - Táborvezetés
     - Rendezvényszervezés
     - Gyerekfelügyelet (bébiszitter)
     - Oktatás/korrepetálás
     - Fordítás
     - Adminisztráció
     - Programvezetés
     - Egyéb

2. **Időzítés:**
   - Munka típusa: Egyszeri / Ismétlődő / Projekt
   - Dátum (egyszeri munkához)
   - Időszak (ismétlődő munkához: tól-ig)
   - Időtartam (órában vagy napokban)
   - Rugalmas időbeosztás? (igen/nem)

3. **Díjazás:**
   - Díjazás típusa: Óradíj / Megbízási díj / Napi díj
   - Összeg (HUF) - pontos összeg megadása kötelező
   - **Ajánlott díj útmutató:** 3000-5000 Ft/óra (nem kötelező betartani)
   - Fizetési mód (készpénz, utalás, egyéb)

4. **Követelmények:**
   - **Szükséges madrihi készségek** (multi-select, MadrihSkill listából)
   - Nyelvtudás
   - Minimális tapasztalat
   - Egyéb követelmények (szabadszöveges)

5. **Láthatóság és kiegészítők:**
   
   **Alap láthatóság (ingyenes):**
   - Csak aktív madrihok látják
   - Alap megjelenés a listában
   
   **Kiterjesztett láthatóság (fizetős):**
   - Minden madrih látja (képzős, veterán, még nem madrih is)
   - Ár: Admin által konfigurálható munkaadói szint szerint
   
   **További kiegészítők (fizetős, opcionális):**
   - **Email értesítő:** Azonnali email küldése az álláskeresői státuszú madrihoknak
   - **Elsőbbségi megjelenés:** Kiemelt pozíció és vizuális kiemelés minden listában
   - **Adomány:** Somer működésének támogatása
   
   **Összesített kedvezmény:** Ha minden kiegészítőt kiválaszt, admin által beállított kedvezmény (alapértelmezés: 20%)

6. **Kapcsolattartás:**
   - Kapcsolattartó neve
   - Email
   - Telefonszám

**Folyamat:**
1. **Hirdetés űrlap kitöltése** (lépésenkénti wizard)
2. **Láthatóság választása:**
   - Alap (ingyenes) - csak aktív madrihok
   - Kiterjesztett (fizetős) - minden madrih
3. **Kosár és checkout:**
   - Kiegészítők kiválasztása:
     * ☐ Kiterjesztett láthatóság
     * ☐ Email értesítő küldése álláskeresőknek
     * ☐ Elsőbbségi megjelenés (kiemelt)
     * ☐ Adomány a Somer működéséhez
   - Ár számítása munkaadói szint szerint:
     * **Alap munkaadó:** Teljes ár
     * **Előfizető (Plus):** Kiterjesztett láthatóság ingyenes, többi teljes ár
     * **Partner:** Egyedi kedvezmény (admin állítja)
     * **Kedvezményes:** Egyedi kedvezmény (admin állítja)
   - Ha minden kiegészítő ki van választva: összesített kedvezmény (alap: 20%)
4. **Stripe fizetés** (csak ha nem ingyenes)
5. **Admin validáció** (ha szükséges)
6. **Hirdetés publikálása**
7. **Email értesítések küldése** (ha kiegészítő aktív)

**Draft mentés:** Bármikor menthető piszkozatként

**Hirdetés életciklus és újraindítás:**
- **Láthatósági időszak:** 
  - Hirdetés N napig látható (munkaadói szint szerint konfigurálható, alapértelmezés: 30 nap)
  - Partner és kedvezményes munkaadók hosszabb időszakot kaphatnak (admin beállítja)
- **Lejárat:**
  - N nap után automatikusan archiválódik (nem látható, nem törlődik)
  - Email értesítés 3 nappal a lejárat előtt: "Hirdetésed hamarosan lejár. Újraindíthatod vagy szerkesztheted."
- **Újraindítás (reactivation):**
  - Munkaadó újraindíthatja a lejárt hirdetést
  - Maximum M újraindítás lehetséges (munkaadói szint szerint, alapértelmezés: 3 alkalom)
  - Újraindításkor:
    * Hirdetés újra láthatóvá válik N napig
    * Újraindítások száma csökken (pl. "Még 2 újraindítás lehetséges")
    * Opcionális: Hirdetés szerkesztése újraindítás előtt
  - **M. újraindítás után:**
    * "Ez volt az utolsó újraindítás" figyelmeztetés
    * Hirdetés véglegesen archiválódik (nem törölhető)
    * Új hirdetés feladása szükséges
- **Dashboard megjelenés:**
  - Aktív hirdetések: Lejárati dátummal (pl. "Még 15 nap")
  - Lejárt hirdetések: "Újraindítás" gomb + hátralévő újraindítások száma
  - Véglegesen archivált: "Archivált" státusz, "Új hirdetés feladása" CTA

### 3.6 Állásböngészés és jelentkezés
**User Stories:**
- **US-040**: Mint madrih, szeretnék böngészni az állások között
- **US-041**: Mint madrih, szeretnék szűrni kategória, dátum, díjazás szerint
- **US-042**: Mint madrih, szeretnék jelentkezni egy állásra
- **US-043**: Mint madrih, szeretném látni, hogy mely állásokra jelentkeztem már

**Funkciók:**
- Lista nézet hirdetésekből
- Szűrési opciók:
  - Kategória (lásd 3.4 szakasz - kategóriák listája)
  - Dátum/időszak
  - Óradíj minimum
  - Munka típusa (egyszeri / ismétlődő / projekt)
  - Régió (Budapest, Nyugat-Magyarország, Kelet-Magyarország, Dél-Magyarország, Észak-Magyarország)
- Keresés kulcsszó alapján
- Állás részletek megtekintése
- "Jelentkezem" gomb
- Jelentkezés során:
  - Motivciós levél/üzenet (opcionális)
  - Profil automatikusan mellékelve
  - Email értesítés a munkaadónak
- "Jelentkezéseim" oldal:
  - Státusz: Jelentkezés elküldve / Megtekintve / Kiválasztva / Elutasítva

**Munka típusok:**
- **Egyszeri**: Egyszeri esemény vagy feladat (pl. egy hétvégés program)
- **Ismétlődő**: Rendszeres, visszatérő munka (pl. heti korrepetálás)
- **Projekt**: Meghatározott időtartamú projekt (pl. 3 hónapos táborvezetés)

**Megjegyzés:** Nincs különbség a kezelésben az egyszeri és ismétlődő munkák között MVP-ben

### 3.6 Jelentkezők kezelése (Munkaadó)
**User Stories:**
- **US-050**: Mint munkaadó, szeretném látni az állásomra jelentkezőket
- **US-051**: Mint munkaadó, szeretnék kommunikálni a jelentkezőkkel
- **US-052**: Mint munkaadó, szeretném kiválasztani a megfelelő jelöltet
- **US-053**: Mint munkaadó, szeretném értékelni a madriht a munka után

**Funkciók:**
- "Hirdetéseim" dashboard
- Jelentkezők listája hirdetésenként
- Jelentkező profil megtekintése (kapcsolati adatok nélkül)
- **Kiválasztási folyamat:**
  - Munkaadó böngészi az összes jelölt profilját
  - Kapcsolati adatok (email, telefonszám) még nem láthatók
  - "Kiválasztom" gomb (1 vagy több fő a hirdetésben megadott létszám szerint)
  - Kiválasztás után a munkaadó hozzáfér a kiválasztott(ak) kapcsolati adataihoz
  - Minden jelentkező email értesítést kap:
    - Kiválasztott: "Gratulálunk, kiválasztottak!"
    - Nem kiválasztott: "A pozíciót betöltötték, köszönjük a jelentkezést"
- Státusz kezelés:
  - Új jelentkezés
  - Megtekintve
  - Kiválasztva
  - Elutasítva
- Email vagy platform belső üzenet (MVP-ben email)
- Munka lezárása után értékelési űrlap:
  - Csillagos értékelés (1-5)
  - Szöveges vélemény
  - Ajánlás mások számára? (igen/nem)

**Kölcsönös értékelési rendszer:**
- **Munkaadó értékeli a madriht:**
  - 1-5 csillag
  - Rövid szöveges értékelés a közös munkáról
  - Értékelés megjelenik a madrih profilján
- **Madrih értékeli a munkaadót:**
  - 1-5 csillag
  - Rövid szöveges értékelés a munkaadóról
  - Értékelés megjelenik a munkaadó profilján
- **Értesítési folyamat:**
  - Munka befejezése + 1 nap: Email értesítés mindkét félnek az értékelés kérésére
  - Ha 3 napon belül nem nyitja meg/nem értékel: 2. emlékeztető email
  - Ha 7 napon belül nem értékel: 3. és utolsó emlékeztető
- **Rangsorolásnál:**
  - Státusz (aktív > képzős > veterán > még nem madrih)
  - Értékelés átlaga (magasabb jobb)
  - Sikeres munkák száma

### 3.7 Admin felület
**User Stories:**
- **US-060**: Mint admin, szeretném látni az összes profilt validálásra váróan
- **US-061**: Mint admin, szeretném látni az összes hirdetést validálásra váróan
- **US-062**: Mint admin, szeretném jóváhagyni vagy elutasítani a profilokat és hirdetéseket
- **US-063**: Mint admin, szeretnék statisztikákat látni a platform használatáról

**Funkciók:**
1. **Dashboard:**
   - Validálásra váró profilok száma
   - Validálásra váró hirdetések száma
   - Aktív állások száma
   - Regisztrált madrihok státusz szerinti bontásban
   - Legfrissebb jelentkezések

2. **Profil validáció:**
   - Profil lista szűrési opciókkal
   - Profil részletes megtekintése
   - Jóváhagyás/Elutasítás gomb
   - Elutasítás esetén indoklás küldése
   
   **Validációs szempontok:**
   - Kitöltöttség (összes kötelező mező kitöltve)
   - Képzési év valódisága (lehet-e ellenőrizni?)
   - Profilkép megfelelősége (nem sértő tartalmú)
   - Aktív évek valódisága (szervezet megerősítése szükséges)
   - **Szigorúság:** Közepesen szigorú - gyors átfutás, csak nyilvánvaló problémák

3. **Hirdetés validáció:**
   - Hirdetések automatikusan megjeleníthetők (MVP-ben engedélyezett)
   - Admin napi összefoglaló email-t kap az új hirdetésekről
   - Rendhagyó vagy nagyobb projektek esetén manuális beavatkozás
   - Hirdetés lista szűrési opciókkal
   - Hirdetés részletes megtekintése
   - Szerkesztési javaslat küldése
   - Hirdetés felfüggesztése vagy törlése

4. **Manuális matching:**
   - Állás és madrih közötti javaslat küldés
   - Direct link küldése a madrihnak

5. **Felhasználó kezelés:**
   - Madrih státusz manuális módosítása
   - Munkaadó szint módosítása (Alap/Előfizető/Partner/Kedvezményes)
   - Fiók felfüggesztése
   - Értékelések moderálása

6. **Platform beállítások (konfigurálható):**
   
   **Kategóriák és dropdown értékek (szerkeszthető):**
   - **Munka kategóriák:** Táborvezetés, Rendezvényszervezés, Gyerekfelügyelet, stb.
   - **Képzés helye:** Szarvas, Somer, Hánoár, Sáhár, Egyéb
   - **MadrihSkill és CivilSkill:** Teljes skill library szerkeszthető (slug, translationKey, order, icon)
   - **Nyelvek listája:** Nyelvek és szintek (A1-C2)
   - **Régiók:** Budapest, Nyugat-Mo., Kelet-Mo., Dél-Mo., Észak-Mo.
   - **Minden enum érték:** Admin felületen szerkeszthető, új értékek hozzáadhatók
   
   **Madrih jelentkezési limitek státuszonként:**
   - Még nem madrih: Max aktív jelentkezések (alapértelmezett: 1)
   - Képzős: Max aktív jelentkezések (alapértelmezett: 3)
   - Aktív: Max aktív jelentkezések (alapértelmezett: korlátlan)
   - Veterán ideiglenes: Max aktív jelentkezések (alapértelmezett: 3)
   - Veterán: Max aktív jelentkezések (alapértelmezett: 3)
   
   **Hirdetés életciklus (munkaadói szintenként konfigurálható):**
   - Hirdetés láthatósági ideje (napokban) - alapértelmezett: 30 nap
   - Maximum újraindítások száma (alapértelmezett: 3)
   - Újraindítás után láthatósági idő újraindul
   - 3. újraindítás után véglegesen archiválódik
   
   **Hirdetés kiegészítők árazása munkaadói szintenként:**
   - Kiterjesztett láthatóság ára (Alap/Előfizető/Partner/Kedvezményes)
   - Email értesítő ára (Alap/Előfizető/Partner/Kedvezményes)
   - Elsőbbségi megjelenés ára (Alap/Előfizető/Partner/Kedvezményes)
   - Összesített kedvezmény % (alapértelmezett: 20%)
   
   **Előfizetési árazás:**
   - Előfizető (Plus) havi díj (alapértelmezett: 5 000 HUF)
   - Partner egyedi kedvezmény %
   - Kedvezményes egyedi kedvezmény %
   
   **Egyéb beállítások:**
   - Státusz automatikus lejárata (hónapokban) - alapértelmezett: 6 hónap
   - Ideiglenes veterán automatikus váltás (hónapokban) - alapértelmezett: 2 hónap
   - Email értesítések időzítése

7. **Riportok és statisztikák:**
   
   **Napi összefoglalók:**
   - Új hirdetések száma és listája
   - Új regisztrációk (madrih és munkaadó)
   - Jelentkezések száma
   - Kiválasztott jelöltek száma
   
   **Heti riportok:**
   - Új regisztrációk száma státusz szerinti bontásban
   - Aktív hirdetések száma kategóriánként
   - Sikeres matchek (kiválasztott jelöltek)
   - Átlagos válaszidő (hirdetés → első jelentkezés)
   - Értékelések átlaga (madrihok és munkaadók)
   - Top 5 legaktívabb madrih
   - Top 5 legtöbb hirdetést feladó munkaadó
   
   **Havi riportok:**
   - Teljes felhasználói bázis (madrih/munkaadó/admin)
   - Madrih státusz eloszlás (aktív/képzős/veterán/stb.)
   - Hirdetések száma kategóriánként (trend)
   - Sikeres matchek aránya (jelentkezés → kiválasztás)
   - Platform engagement metrikák:
     - Átlagos bejelentkezési gyakoriság
     - Átlagos munkák/madrih
     - Átlagos hirdetések/munkaadó
   - Régiók szerinti eloszlás (ha releváns)
   - Legkeresettebb madrihi készségek (MadrihSkill)
   
   **Valós idejű dashboard metrikák:**
   - Aktív felhasználók (madrih/munkaadó)
   - Nyitott hirdetések száma
   - Aktív jelentkezések
   - Validálásra váró profilok/hirdetések
   - Lejáró aktív madrih státuszok (2 héten belül)
   
   **Exportálható riportok:**
   - CSV/Excel export minden riporthoz
   - Testre szabható dátumtartományok
   - Szűrhető adatok (státusz, kategória, régió)

---

## 3.8 Kommunikációs értesítések (MVP)

**Email értesítési stratégia - Best practices alapján:**

### Madrih értesítések:

**Profil és státusz változások:**
- ✅ Sikeres regisztráció (welcome email)
- ✅ Profil jóváhagyva (validálás után)
- ✅ Profil elutasítva (indoklással)
- ✅ Státusz lejár 14 napon belül (figyelmeztetés)
- ✅ Státusz lejár 7 napon belül (második figyelmeztetés)
- ✅ Státusz automatikusan "Veterán ideiglenes"-re változott
- ✅ Státusz újra aktív lett (admin hitelesítés után)

**Állásokkal kapcsolatos:**
- ✅ Új állás megjelent - **Csak álláskeresői státuszú madrihoknak** (heti összefoglaló ajánlott állásokról)
- ✅ Hirdetés email értesítő - **Ha a munkaadó megvásárolta ezt a kiegészítőt**, azonnal email az összes álláskeresői státuszú madrihnak
- ✅ Állásra jelentkezés megerősítése
- ✅ Jelentkezést megtekintették
- ✅ Kiválasztottak az állásra (gratulációs email + kapcsolati adatok)
- ✅ Nem választottak ki (udvarias elutasítás)
- ✅ Állás, amire jelentkeztél, módosult
- ✅ Állás, amire jelentkeztél, törlésre került

**Értékelésekkel kapcsolatos:**
- ✅ Munka után +1 nap: Értékelési kérés
- ✅ +4 nap: Emlékeztető értékelésre (ha nem reagált)
- ✅ +8 nap: Utolsó emlékeztető értékelésre
- ✅ Új értékelést kaptál (munkaadótól)

### Munkaadó értesítések:

**Profil és hirdetés változások:**
- ✅ Sikeres regisztráció (welcome email)
- ✅ Hirdetés jóváhagyva
- ✅ Hirdetés elutasítva (indoklással)
- ✅ Hirdetés módosítási javaslat (admin-tól)

**Jelentkezésekkel kapcsolatos:**
- ✅ Új jelentkezés érkezett (azonnali email)
- ✅ Napi összefoglaló (ha több jelentkezés érkezett)
- ✅ Hirdetés lejár 3 napon belül
- ✅ Hirdetés lejárt (meghosszabbítási lehetőség)

**Értékelésekkel kapcsolatos:**
- ✅ Munka után +1 nap: Értékelési kérés
- ✅ +4 nap: Emlékeztető értékelésre (ha nem reagált)
- ✅ +8 nap: Utolsó emlékeztető értékelésre
- ✅ Új értékelést kaptál (madrihtól)

### Admin értesítések:

**Napi összefoglalók:**
- ✅ Új regisztrációk (madrih és munkaadó)
- ✅ Új hirdetések száma és listája
- ✅ Validálásra váró profilok/hirdetések
- ✅ Lejáró aktív státuszok (madrihok)

**Azonnali értesítések:**
- ✅ Felhasználói bejelentés (spam, visszaélés)
- ✅ Rendkívül nagy projekt hirdetés érkezett
- ✅ Kritikus hiba a rendszerben

**Heti/havi összefoglalók:**
- ✅ Platform használati statisztikák
- ✅ Sikeres matchek száma
- ✅ Felhasználói visszajelzések

### Értesítési preferenciák (Később - Fázis 2):
- Email frekvencia beállítása (azonnali/napi/heti)
- Értesítés típusok ki/bekapcsolása
- Push notification beállítások (ha mobil app)
- SMS értesítések (opcionális)

---

## 4. Nem-MVP funkciók (Jövőbeli fejlesztések)

### 4.1 Fázis 2
- **Beépített chat:** Valós idejű üzenetküldés a platformon belül
- **Értesítési központ:** In-app és push értesítések, értesítési preferenciák
- **Kedvencek:** Madrihok mentése kedvencek közé
- **Ajánlórendszer:** AI-alapú állásajánlás madrihoknak profilúk és képességeik alapján
- **Ajánló program:** Madrihok ajánlhatnak másokat, jutalom rendszer
- **Fizetési integráció:** Stripe vagy PayPal a hirdetési díjak beszedésére
- **SMS értesítések:** Kritikus értesítésekhez (jelentkezés elfogadva, munka holnap)

### 4.2 Fázis 3
- **Mobil alkalmazás:** iOS és Android natív app
- **Календár integráció:** Google Calendar szinkronizáció
- **Csapatmunka:** Több madrih együttes jelentkezése
- **Szerződésgenerálás:** Automatikus megbízási szerződés készítés
- **Analitika madrihoknak:** Saját statisztikák (jelentkezések, sikerráta)
- **Közösségi funkciók:** Madrih fórum, tudásmegosztás

---

## 5. Felhasználói folyamatok (User Flows)

### 5.1 Madrih regisztráció és első jelentkezés
```
1. Főoldal → "Regisztráció madrihként"
2. Strapi regisztráció (email vagy Google/Facebook OAuth)
3. Email megerősítés
4. Onboarding wizard:
   Step 1: Alapadatok (név, telefon, profilkép)
   Step 2: Madrihi háttér (képzés, aktív évek)
   Step 3: Képességek és erősségek
   Step 4: Nyelvek és egyéb kompetenciák
5. "Profil elküldve validálásra" üzenet
6. Admin validálja → Email értesítés
7. Bejelentkezés → Dashboard
8. Állásböngészés → Szűrés/keresés
9. Állás részletek megtekintése
10. "Jelentkezem" → Motivációs üzenet (opcionális)
11. Megerősítés → "Jelentkezéseim" oldalon látható
```

### 5.2 Munkaadó hirdetés feladása és kiválasztás
```
1. Főoldal → "Állás feladása"
2. Strapi regisztráció (email vagy Google/Facebook OAuth)
3. Email megerősítés
4. Hirdetés űrlap kitöltése
5. Láthatóság választása (aktív/minden madrih)
6. Előnézet → "Küldés"
7. "Hirdetés elküldve validálásra" üzenet
8. Admin validálja → Email értesítés
9. Bejelentkezés → "Hirdetéseim" dashboard
10. Jelentkezések megtekintése
11. Jelentkező profiljának böngészése
12. Email kommunikáció
13. "Kiválasztom" gomb → Státusz frissül
14. Munka elvégzése
15. Értékelési űrlap kitöltése
```

### 5.3 Admin validációs folyamat
```
1. Admin bejelentkezés
2. Dashboard → "X profil vár validálásra"
3. Profil lista megnyitása
4. Profil részletes áttekintése
5. Ellenőrzés:
   - Van-e kitöltve minden kötelező mező?
   - Megfelelő-e a profilkép?
   - Valós-e a madrihi háttér?
6a. Jóváhagyás → Email a madrihnak → Profil aktív
6b. Elutasítás → Indoklás → Email a madrihnak
```

---

## 6. Üzleti modell és díjszabás

### 6.1 Munkaadói szintek

**1. Alap (Ingyenes regisztráció)**
- Alap láthatóságú hirdetések feladása (csak aktív madrihok látják) - ingyenes
- Minden hirdetés kiegészítőért fizetni kell
- Nincs hozzáférés a madrih galériához

**2. Előfizető (Plus) - Havi előfizetés**
- **Ár:** Admin által konfigurálható (ajánlott: 15 000 - 25 000 HUF/hó)
- **Előnyök:**
  - Korlátlan hirdetés kiterjesztett láthatósággal (minden madrih látja)
  - Hozzáférés a madrih galériához (böngészés, szűrés, profilok megtekintése)
  - Email értesítő és adomány ingyenes minden hirdetéshez
  - Elsőbbségi megjelenésért továbbra is fizetni kell
- **Lemondás:** A munkaadó profil beállításokban bármikor lemondható

**3. Partner (Egyedi megállapodás)**
- Nonprofit szervezetek, stabil partnerek
- Egyedi kedvezmények admin által
- Személyre szabott feltételek

**4. Kedvezményes (Egyedi megállapodás)**
- Közösségi szervezetek, oktatási intézmények
- Admin által beállított kedvezmény
- Speciális díjszabás

### 6.2 Hirdetési kiegészítők árazása

**Admin által konfigurálható árak munkaadói szintenként:**

| Kiegészítő | Alap | Előfizető | Partner | Kedvezményes |
|------------|------|-----------|---------|--------------|
| Kiterjesztett láthatóság | 5000 Ft | INGYENES | Admin állítja | Admin állítja |
| Email értesítő küldése | 2000 Ft | INGYENES | Admin állítja | Admin állítja |
| Elsőbbségi megjelenés | 8000 Ft | 8000 Ft | Admin állítja | Admin állítja |
| Adomány | Bármennyi | Bármennyi | Bármennyi | Bármennyi |

**Összesített kedvezmény:** Admin állítja (alapértelmezés: 20% ha minden kiegészítőt kiválaszt)

### 6.3 MVP fázis (első 3-6 hónap)
- **Minden funkció ingyenes** a platform tesztelésére és felhasználói bázis építésére
- Fizetési funkciók fejlesztése és tesztelése
- Stripe integráció előkészítése

### 6.4 Monetizáció bevezetése (MVP után)
1. **Fokozatos bevezetés:**
   - Értesítés minden felhasználónak 30 nappal előtte
   - Átmeneti időszak kedvezményes árazással
   - Korai regisztrálók számára exkluzív árak

2. **Fizetési módok:**
   - Stripe online fizetés (bankkártya)
   - Átutalás (nagyobb összegek esetén)
   - Számlázás (cégeknek)

---

## 7. Siker metrikák (KPI-k)

### 7.1 Felhasználói növekedés
- Regisztrált madrihok száma (havi növekedés)
- Aktív státuszú madrihok aránya
- Regisztrált munkaadók száma
- Visszatérő munkaadók aránya

### 7.2 Engagement
- Napi aktív felhasználók (DAU)
- Heti aktív felhasználók (WAU)
- Átlagos session időtartam
- Jelentkezések száma / madrih / hó

### 7.3 Matching hatékonyság
- Sikeres matchek aránya (jelentkezések / kiválasztások)
- Átlagos idő a hirdetés feladásától a kiválasztásig
- Elutasított hirdetések aránya (admin)
- Teljesített munkák száma

### 7.4 Minőségi mutatók
- Átlagos értékelés (madrihok)
- Átlagos értékelés (munkaadók)
- Panaszok száma
- Profil/hirdetés validációs visszautasítási ráta

### 7.5 Üzleti metrikák
- MRR (Monthly Recurring Revenue) - MVP után
- Hirdetési díjak bevétele
- Customer Acquisition Cost (CAC)
- Lifetime Value (LTV)

---

## 8. Technikai követelmények

### 8.1 Teljesítmény
- Oldalbetöltési idő: < 2 másodperc
- API válaszidő: < 500ms
- 99.5% uptime
- Képfeltöltés: max 5 MB, automatikus tömörítés

### 8.2 Skálázhatóság
- Min. 1000 egyidejű felhasználó támogatása
- Min. 10 000 regisztrált madrih
- Min. 5 000 aktív hirdetés

### 8.3 Biztonság és GDPR
- HTTPS minden oldalon
- **GDPR compliance:**
  - Adatvédelmi tisztviselő (DPO): Bedő Márton
  - Jogi tanácsadó bevása: Somer jogásza segít az ÁSZF és adatvédelmi nyilatkozat elkészítésében
  - Cookie consent banner szükséges (GDPR követelmény)
  - **Adatmegőrzési időszak:**
    - Törölt felhasználó adatai: 60 napig
    - Lezárt állások: 7 napig láthatóak
    - Értékelések: határozatlan ideig (TODO: véglegesítés)
- Adatvédelem (személyes adatok titkosítása)
- Strapi Users & Permissions native JWT auth security
- Role-based access control (RBAC)

### 8.4 Kompatibilitás
- **Desktop böngészők:** Chrome, Firefox, Safari, Edge (utolsó 2 verzió)
- **Mobil böngészők:** iOS Safari, Android Chrome
- **Reszponzív design:** 320px - 1920px+ szélesség

### 8.5 Hozzáférhetőség
- WCAG 2.1 AA szint
- Képernyőolvasó támogatás
- Billentyűzetes navigáció
- Megfelelő kontraszt arányok

---

## 9. Kockázatok és kihívások

### 9.1 Technikai kockázatok
- **Strapi testreszabhatósága:** Komplex üzleti logika implementálása
- **Strapi Users & Permissions:** OAuth provider konfiguráció, RBAC szerepkör-alapú hozzáférés megfelelő beállítása
- **Skálázhatóság:** Kezdeti architektúra jövőbeli növekedésre optimalizálása

**Mitigáció:**
- Részletes technikai tervezés előre
- Proof of Concept (PoC) kritikus funkciókhoz
- Tapasztalt fejlesztők bevonása

### 9.2 Felhasználói kockázatok
- **Alacsony kezdeti felhasználói bázis:** Nincs elég madrih vagy hirdetés
- **Státusz hitelesítés nehézsége:** Hogyan ellenőrizzük, hogy valaki aktív?
- **Spam hirdetések:** Irreleváns vagy rossz minőségű hirdetések

**Mitigáció:**
- Kezdeti seed adatok (ismert madrihok meghívása)
- Együttműködés Somer központtal a státusz ellenőrzéshez
- Szigorú admin validáció MVP-ben

### 9.3 Üzleti kockázatok
- **Monetizáció nehézségei:** Felhasználók nem hajlandóak fizetni
- **Konkurencia:** Más job board platformok
- **Seasonality:** Nyári szezonalitás (táborok idején több munka)

**Mitigáció:**
- Fokozatos díjbevezetés, átlátható kommunikáció
- Niche pozicionálás (zsidó közösség specifikus)
- Off-season promóciók, egyéb munka kategóriák népszerűsítése

---

## 10. Roadmap és ütemterv

### 10.1 Fázis 0: Tervezés (4 hét)
- **Hét 1-2:** Részletes követelmények finalizálása, design system
- **Hét 3:** Technikai architektúra tervezés, Strapi modell design
- **Hét 4:** Wireframe-ek, user flow-k véglegesítése

### 10.2 Fázis 1: MVP fejlesztés (8-10 hét)
- **Hét 1-2:** Strapi backend setup, OAuth providers konfiguráció (Google, Facebook)
  - Content types létrehozása
  - API endpoints definiálása
  - Auth flow implementálása
  
- **Hét 3-4:** React frontend alapok
  - Routing setup
  - Design system komponensek
  - Layout struktúra
  
- **Hét 5-6:** Core funkciók - Madrih oldal
  - Regisztráció és onboarding
  - Profil létrehozás és szerkesztés
  - Állásböngészés és szűrés
  - Jelentkezés funkció
  
- **Hét 7-8:** Core funkciók - Munkaadó oldal
  - Regisztráció
  - Hirdetés feladás
  - Jelentkezők kezelése
  - Értékelési rendszer
  
- **Hét 9:** Admin felület
  - Dashboard
  - Validációs workflow
  - Felhasználó kezelés
  
- **Hét 10:** Tesztelés és bugfixek
  - Unit tesztek
  - Integrácios tesztek
  - User acceptance testing (UAT)

### 10.3 Fázis 2: Beta launch (2 hét)
- Soft launch kis felhasználói körrel (50-100 madrih)
- Feedback gyűjtés
- Iteráció a visszajelzések alapján

### 10.4 Fázis 3: Public launch (ongoing)
- Marketing kampány
- Somer hálózaton keresztüli promóció
- Folyamatos fejlesztés és optimalizáció

---

## 11. Technikai döntések és konfiguráció

### 11.1 Hosting és infrastruktúra
**Választott platform:** Azure és Cloudflare
- **Indoklás:** NGO kredit elérhető (2000 USD/év Azure credit)
- **Részletek:** Lásd `AZURE_CLOUDFLARE_SUMMARY.md` és `TECHNICAL_ARCHITECTURE.md`

### 11.2 Nyelvi támogatás (Internationalization - i18n)
**Teljes többnyelvűség:** Platform korlátlan számú nyelvet támogat
- **MVP nyelvek:** Magyar (hu) és angol (en)
- **Bővíthetőség:** Admin bármikor hozzáadhat új nyelveket az admin felületen
- **Implementáció:** 
  - **Frontend:** react-i18next könyvtár
  - **Backend:** Strapi i18n plugin (minden content type lokalizálható)
  - **Nyelvi fájlok:** JSON formátumban tárolva (`/src/i18n/locales/{lang}.json`)
  - **Fallback:** Ha fordítás hiányzik, angol (en) szöveg jelenik meg
- **Admin nyelvi kezelés:**
  - Új nyelv hozzáadása: nyelv kód (pl. "de", "fr"), név (pl. "Deutsch", "Français")
  - Nyelvi fájlok feltöltése/szerkesztése az admin felületen
  - Státusz: Aktív / Inaktív (csak aktív nyelvek jelennek meg a nyelvi választóban)
- **Fordítás:**
  - Professzionális fordítás szükséges minden új nyelvhez
  - Később: közösségi fordítás lehetősége (crowdsourcing)
- **Best practices:**
  - Minden szöveg kulcs alapú (`"profile.title": "Profil"`)
  - Dátum/idő formázás locale szerint (date-fns vagy Intl API)
  - Számok, pénznemek formázása locale szerint
  - Pluralizáció támogatása (i18next plural support)
  - RTL (right-to-left) nyelvek támogatása (pl. héber) - később
- **Felhasználói élmény:**
  - Nyelvi választó a header-ben (zászló ikonok vagy nyelv nevek)
  - Felhasználó választása localStorage-ben tárolva
  - Első látogatáskor böngésző nyelve alapján alapértelmezett

### 11.3 Enum és kategória kezelés (Externalizáció)
**Cél:** Minden dropdown és kategória admin által szerkeszthető legyen
- **Editable enums (admin felületen szerkeszthető):**
  - Munka kategóriák (Táborvezetés, Rendezvényszervezés, stb.)
  - Képzés helye (Somer, MAROM, MAOIH, stb.)
  - MadrihSkill library (fix lista, 20-40 elem)
  - CivilSkill library (széles lista, bővíthető)
  - Nyelvek (Magyar, Angol, Héber, stb.)
  - Régiók (Budapest, Nyugat-Magyarország, stb.)
  - Díjazás típusok (Óradíj, Megbízási díj, Napi díj)
  - Munka típusok (Egyszeri, Ismétlődő, Projekt)
- **Implementáció:**
  - **Database:** Külön `Configuration` content type Strapiban
  - **Struktúra:**
    ```json
    {
      "categoryType": "job_categories",
      "values": [
        {"key": "camp_leadership", "label_hu": "Táborvezetés", "label_en": "Camp Leadership", "order": 1, "active": true},
        {"key": "event_organization", "label_hu": "Rendezvényszervezés", "label_en": "Event Organization", "order": 2, "active": true}
      ]
    }
    ```
  - **Backend:** API endpoint minden enum típushoz (`/api/config/job-categories`, `/api/config/regions`, stb.)
  - **Frontend:** Dinamikusan tölti be az enum értékeket az API-ból, cache-eli localStorage-ben
  - **Admin UI:**
    - "Kategóriák kezelése" menüpont
    - Enum típus választása (munka kategóriák, skill-ek, stb.)
    - CRUD műveletek: új érték hozzáadása, szerkesztés, törlés, sorrend változtatás
    - Aktív/Inaktív státusz (inaktív értékek nem jelennek meg a dropdown-okban)
    - Lokalizáció: minden enum értékhez fordítások az aktív nyelvekhez
- **Migráció:**
  - Kezdeti értékek seed script-tel feltöltve (lásd 3.4 szakasz)
  - Később admin bővítheti/szerkesztheti az értékeket
- **Validáció:**
  - Enum key egyedi (pl. "camp_leadership")
  - Legalább 1 aktív érték minden enum típusban
  - Törlés előtt ellenőrzés: használatban van-e? (ha igen, csak inaktiválni lehet)

### 11.4 Tervezési döntések
- [ ] Design system választás (Material UI, Chakra UI, shadcn/ui)
- [x] Hosting platform: Azure + Cloudflare
- [x] Image storage: Cloudflare Images (100k images/hó ingyenes)
- [x] Email service: Azure Communication Services
- [ ] Analytics tool (Google Analytics, Mixpanel, Plausible)

---

## 12. Nyitott kérdések

**Megjegyzés:** Az alábbi kérdések többségét megválaszoltad az interjúban. A megválaszolt kérdéseket elvettem, csak a nyitottak maradnak:

### 12.1 Státusz hitelesítés
- [ ] Van-e központi nyilvántartás a madrihokról a Somernél?
- [ ] Milyen dokumentáció szükséges az aktív státusz igazolásához?

### 12.2 Állás kategóriák
- [ ] Véglegesítsük a munka kategóriák listáját? (Lásd 3.4 szakasz)
- [ ] Szükséges-e kiegészítő kategóriák?

### 12.3 Értékelések
- [ ] Értékelések örökké megmaradnak, vagy időkorlát van?

### 12.4 Marketing
- [ ] Beta tesztelők listája készen van? Hány fő madrih és munkaadó?
- [ ] Van-e tervezett launch event vagy kampány?

### 12.5 Brand és design
- [ ] Van-e létező brand guideline (színek, logó, fontok)?
- [ ] Domain név végleges: munka.madrih.hu?

---

## 13. Függelékek

### 13.1 Fogalomtár
- **Madrih:** Ifjúsági vezető, általában zsidó közösségben aktív
- **Somer / Hasomer Hacair:** Zsidó ifjúsági mozgalom
- **MVP:** Minimum Viable Product - minimálisan működőképes termék
- **RBAC:** Role-Based Access Control - szerepkör-alapú hozzáférés-kezelés

### 13.2 Hivatkozások
- Strapi dokumentáció: https://docs.strapi.io/
- Strapi Users & Permissions: https://docs.strapi.io/dev-docs/plugins/users-permissions
- Strapi OAuth: https://docs.strapi.io/dev-docs/providers
- React best practices: https://react.dev/

---

**Dokumentum státusza:** Ez egy élő dokumentum, amely a projekt során folyamatosan frissül a döntések és visszajelzések alapján.

**Következő lépések:**
1. Stakeholder review és jóváhagyás
2. Nyitott kérdések megválaszolása
3. Technikai architektúra dokumentum elkészítése
4. Design mockup-ok készítése
