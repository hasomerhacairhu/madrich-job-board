# Development Roadmap
## Madrih Job Board Platform

**Verzió:** 1.5  
**Dátum:** 2025-12-25  
**MVP Launch Target:** 10-12 hét

---

## 1. Projekt áttekintés

### 1.1 Fázisok összefoglalása

```
Fázis 0: Setup & Planning          ━━━━━━━━ 1 hét
Fázis 1: Core Infrastructure       ━━━━━━━━━━━━━━━━ 2 hét
Fázis 2: Madrih Features           ━━━━━━━━━━━━━━━━━━━━ 3 hét
Fázis 3: Employer Features         ━━━━━━━━━━━━━━ 2 hét
Fázis 4: Admin Features            ━━━━━━━━━━ 1.5 hét
Fázis 5: Testing & Polish          ━━━━━━━━━━ 1.5 hét
─────────────────────────────────────────────────────
Total:                             11 hét (MVP)
```

### 1.2 Team & Resources

**Ajánlott csapat:**
- **1 Full-stack fejlesztő** (vagy 1 frontend + 1 backend)
- **1 UX/UI designer** (első 2 hét, majd review-k)
- **1 Project Manager / Product Owner** (part-time)
- **Hasomer Hacair kapcsolattartó** (validation, testing)

**Eszközök:**
- **Project management:** Jira, Linear, vagy Trello
- **Design:** Figma
- **Communication:** Slack/Discord
- **Code repository:** GitHub
- **Documentation:** Notion vagy Confluence

---

## 2. Fázis 0: Setup & Planning (1 hét)

**Cél:** Projekt előkészítés, infrastruktúra setup, design finalizálás

### Hét 1: Setup & Design

**Napok 1-2: Projekt inicializáció**
- [ ] GitHub repository létrehozása
  - `main`, `develop` branch setup
  - Branch protection rules
  - `.gitignore` konfigurálása
- [ ] Projekt struktúra létrehozása
  - `frontend/` - Vite + React + TypeScript scaffold
  - `backend/` - Strapi projekt inicializálás
  - `docs/` - Dokumentációk (már meglévő)
- [ ] Development environment setup
  - Docker Compose fájl (MariaDB 10.11+, Redis opcionális)
  - `.env.example` fájlok
  - ESLint + Prettier konfiguráció
  - Git hooks (Husky) - pre-commit linting
- [ ] External services regisztráció
  - **OAuth Providers:** Google Cloud Console, Facebook Developers (API credentials)
  - **Azure Portal:** Azure fiók (2000 USD kredit/év)
  - **Cloudflare:** Fiók létrehozása (ingyenes tier)
  - **Azure Database for MariaDB:** Managed service setup (Azure kredit)
  - **Cloudflare Images:** Képfeltöltés setup (100k kép/hó ingyenes)
  - **Azure Communication Services:** Email setup (500 email/hó ingyenes)

**Napok 3-5: Design finalizálás**
- [ ] Brand colors véglegesítése (Somer színek)
- [ ] Figma design system létrehozása
  - Component library (buttons, inputs, cards, stb.)
  - Color palette
  - Typography
  - Spacing system
- [ ] Key screens design (high-fidelity)
  - Landing page
  - Madrih onboarding wizard
  - Job listing page
  - Madrih dashboard
  - Employer dashboard
  - Admin validation screens
- [ ] Mobile designs
- [ ] Design review meeting stakeholderekkel

**Deliverables:**
- ✅ Git repository with basic structure
- ✅ Development environment running locally
- ✅ External services configured
- ✅ Figma design system and mockups
- ✅ Project board with initial tickets

---

## 3. Fázis 1: Core Infrastructure (2 hét)

**Cél:** Alapvető infrastruktúra és autentikáció működésbe hozása

### Hét 2: Backend Core

**Napok 1-2: Strapi alapok**
- [ ] Strapi v4 telepítése és konfiguráció
- [ ] MariaDB kapcsolat beállítása
- [ ] TypeScript aktiválás
- [ ] Cloudflare Images plugin setup (file upload)
- [ ] Azure Communication Services email plugin
- [ ] Email plugin setup (Resend/SendGrid)
- [ ] Admin panel elérhetővé tétele
- [ ] Első admin user létrehozása

**Napok 3-4: Content Types (Part 1)**
- [ ] User content type (Strapi Users & Permissions)
  - Roles: Public, Madrih, Employer, Dual, Admin
  - Email confirmation enabled
- [ ] MadrihSkill és CivilSkill content types
  - Schema definition
  - Seed script létrehozása (Inquirer-based interactive)
- [ ] Madrih content type
  - Schema definition (`schema.json`)
  - Components: `ActiveYear`, `Language`
  - Relations: User, Skills
  - Lifecycle hooks (profile completeness check)
- [ ] Employer content type
  - Schema definition
  - Relations: User

**Nap 5: Strapi Auth Configuration**
- [ ] OAuth providers setup (Google, Facebook)
  - Configure client IDs and secrets
  - Redirect URIs setup
- [ ] JWT token configuration (access + refresh)
- [ ] RBAC policies (role check middleware)
- [ ] Test endpoints létrehozása auth teszteléshez

**Deliverables:**
- ✅ Strapi futó backend MariaDB-vel
- ✅ Content types: User, MadrihSkill, CivilSkill, Madrih, Employer
- ✅ Strapi Users & Permissions configured with OAuth
- ✅ Seed data: MadrihSkill és CivilSkill

### Hét 3: Frontend Core

**Napok 1-2: React App Setup**
- [ ] Vite + React + TypeScript projekt
- [ ] Tailwind CSS setup
- [ ] shadcn/ui komponensek telepítése
  - Button, Input, Card, Badge, Avatar, Dialog, Toast, stb.
- [ ] React Router v6 konfiguráció
  - Route-ok definiálása
  - Protected route wrapper
- [ ] TanStack Query setup
  - Query client konfiguráció
  - DevTools
- [ ] Zustand store-ok (auth, UI state)
- [ ] Axios API client setup
  - Base URL
  - Interceptors (JWT token injection)

**Napok 3-4: Authentication & Layout**
- [ ] Strapi auth integration
  - Login/Register komponensek
  - OAuth buttons (Google, Facebook)
  - JWT token management (localStorage)
  - useAuth hook (context)
- [ ] Role selection flow (madrih vs employer)
- [ ] Layout komponensek
  - PublicLayout (Header, Footer)
  - DashboardLayout (Sidebar, Header)
  - Mobile responsive navigation

**Nap 5: Landing Page**
- [ ] Landing page implementálás
  - Hero section
  - Features section
  - Statistics section
  - How it works
  - Latest jobs preview (mock data)
  - CTA sections
- [ ] Responsive design

**Deliverables:**
- ✅ React app futó Vite-tal
- ✅ Strapi authentication integration (email + OAuth)
- ✅ Basic layout komponensek
- ✅ Landing page (mock data-val)
- ✅ Routing struktúra

---

## 4. Fázis 2: Madrih Features (3 hét)

**Cél:** Madrih használati esetek teljes körű implementálása

### Hét 4: Madrih Onboarding & Profile

**Napok 1-3: Onboarding Wizard**
- [ ] TypeScript types (Madrih, ActiveYear, Language)
- [ ] Multi-step form komponens (5 lépés)
  - Step 1: Alapadatok (név, telefon, profilkép)
  - Step 2: Madrihi háttér (képzés, hely)
  - Step 3: Aktív évek (dinamikus lista)
  - Step 4: Képességek (multi-select)
  - Step 5: Nyelvek és bemutatkozás
- [ ] Progress bar komponens
- [ ] Form validation (Zod schemas)
- [ ] Image upload (Cloudinary)
- [ ] State management (useState vagy Zustand)
- [ ] API integration: `POST /api/madrichim/me`

**Napok 4-5: Profile Management**
- [ ] Profile view page
- [ ] Profile edit mode
- [ ] Profile completeness indicator
- [ ] Validation status display (pending/validated)
- [ ] API integration: `GET /api/madrichim/me`, `PUT /api/madrichim/me`
- [ ] Success/error toast notifications

**Deliverables:**
- ✅ Madrih onboarding wizard teljes
- ✅ Profile CRUD működik
- ✅ Strapi API: Madrih endpoints

### Hét 5: Job Browsing & Application

**Napok 1-2: Backend - Job Listing & Application**
- [ ] JobListing content type
  - Schema definition
  - Relations: Employer, Skills, Applications
  - Lifecycle hooks (auto-expire)
- [ ] Application content type
  - Schema definition
  - Relations: Madrih, JobListing
  - Unique constraint (madrih + job)
- [ ] API endpoints:
  - `GET /api/job-listings/public` (public jobs)
  - `GET /api/job-listings/public/:id` (job detail)
  - `POST /api/applications` (apply)
  - `GET /api/applications/me` (my applications)
- [ ] Email notification: New application to employer

**Napok 3-5: Frontend - Job Browsing**
- [ ] Job listing page
  - Job cards (grid layout)
  - Filters (category, date, compensation, skills)
  - Search bar
  - Pagination
- [ ] Job detail page
  - Full job information
  - Employer info
  - "Apply" button
- [ ] Application dialog
  - Cover letter textarea
  - File upload (optional)
  - Submit application
- [ ] "My Applications" page
  - Application list with status
  - Tabs (all, submitted, viewed, accepted, rejected)
- [ ] API integration: useJobs, useJobById, useCreateApplication hooks

**Deliverables:**
- ✅ Job listing and application backend
- ✅ Job browsing UI with filters
- ✅ Application submission flow
- ✅ My Applications dashboard

### Hét 6: Madrih Dashboard & Gallery

**Napok 1-2: Madrih Dashboard**
- [ ] Dashboard layout
- [ ] Statistics cards (applications, views, rating)
- [ ] Profile status alert (validation pending)
- [ ] Recommended jobs section (simple query: match skills)
- [ ] Recent activity feed
- [ ] API integration: `GET /api/admin/stats` (for own stats)

**Napok 3-4: Madrih Gallery (Public)**
- [ ] Backend: `GET /api/madrichim/public` endpoint
  - Only validated profiles
  - Pagination
  - Filters (status, skills, rating)
- [ ] Frontend: Madrih gallery page
  - Madrih card grid
  - Filters (status, skills, languages)
  - Search
  - Profile detail modal/page
- [ ] Public profile view (for employers)

**Nap 5: Polish & Bug fixes**
- [ ] E2E testing madrih flow
- [ ] Bug fixes
- [ ] Responsive design tweaks
- [ ] Loading states, error handling

**Deliverables:**
- ✅ Madrih dashboard functional
- ✅ Public madrih gallery
- ✅ Madrih features teljes (onboarding → application → dashboard)

---

## 5. Fázis 3: Employer Features (2 hét)

**Cél:** Employer funkciók implementálása (hirdetés feladás, jelentkezők kezelése, értékelés)

### Hét 7: Job Posting & Dashboard

**Napok 1-2: Backend - Employer & Job Management**
- [ ] Employer profile endpoints:
  - `GET /api/employers/me`
  - `PUT /api/employers/me`
- [ ] Job CRUD endpoints (authenticated):
  - `POST /api/job-listings` (create, pending status)
  - `PUT /api/job-listings/:id` (own jobs only)
  - `DELETE /api/job-listings/:id` (draft/pending only)
  - `GET /api/job-listings/my` (own jobs)
- [ ] Validation: Only employer role can create jobs
- [ ] Email notification: Job created (pending validation)

**Napok 3-5: Frontend - Job Creation**
- [ ] Multi-step job creation form (4 steps)
  - Step 1: Alapadatok (cím, kategória, típus, helyszín)
  - Step 2: Időzítés (dátumok, időtartam)
  - Step 3: Díjazás (típus, összeg)
  - Step 4: Részletek (leírás, követelmények, kapcsolat)
- [ ] Rich text editor (description)
- [ ] Skill multi-select
- [ ] Visibility toggle (active-only vs all)
- [ ] Preview modal
- [ ] API integration: useCreateJob, useUpdateJob hooks
- [ ] Employer dashboard
  - "My Jobs" list with tabs (active, pending, closed)
  - Application count badges
  - Quick actions (edit, view applicants, delete)

**Deliverables:**
- ✅ Job creation flow teljes
- ✅ Employer dashboard működik
- ✅ Job CRUD backend endpoints

### Hét 8: Applicant Management & Rating

**Napok 1-2: Backend - Application Management**
- [ ] Applicant endpoints:
  - `GET /api/job-listings/:id/applications` (own job's applicants)
  - `PUT /api/applications/:id/status` (accept/reject)
- [ ] Business logic:
  - Accept application → job status = closed
  - Reject application → status = rejected
- [ ] Email notifications:
  - Application accepted
  - Application rejected
- [ ] Rating content type
  - Schema definition
  - Relations: Madrih, Employer, JobListing
  - Unique constraint (madrih + employer + job)
- [ ] Rating endpoint:
  - `POST /api/ratings` (create rating)
- [ ] Average rating calculation (lifecycle hook)

**Napok 3-4: Frontend - Applicant Management**
- [ ] Applicants page (for a specific job)
  - Applicant list with profile preview
  - Filters (status)
  - Sort (rating, date)
  - Applicant detail view (modal or expand)
  - Accept/Reject buttons
  - Confirmation dialogs
- [ ] API integration: useJobApplications, useUpdateApplicationStatus

**Nap 5: Frontend - Rating System**
- [ ] Rating form (after job completion)
  - Star rating (1-5)
  - Review textarea
  - "Would recommend" toggle
  - Category ratings (optional)
  - Public/private toggle
- [ ] Rating display on madrih profile
- [ ] API integration: useCreateRating
- [ ] Email reminder (backend cron job - later)

**Deliverables:**
- ✅ Applicant management flow teljes
- ✅ Rating system működik
- ✅ Employer features teljes

---

## 6. Fázis 4: Admin Features (1.5 hét)

**Cél:** Admin funkciók (validáció, felhasználó kezelés, statisztikák)

### Hét 9: Admin Dashboard & Validation

**Napok 1-2: Backend - Admin Endpoints**
- [ ] Admin stats endpoint:
  - `GET /api/admin/stats` (users, jobs, applications, ratings)
- [ ] Madrih validation endpoints:
  - `GET /api/admin/madrichim/pending`
  - `PUT /api/admin/madrichim/:id/validate`
  - `PUT /api/admin/madrichim/:id/reject`
- [ ] Job validation endpoints:
  - `GET /api/admin/job-listings/pending`
  - `PUT /api/admin/job-listings/:id/validate`
  - `PUT /api/admin/job-listings/:id/reject`
- [ ] User management endpoint:
  - `GET /api/admin/users`
  - `PUT /api/admin/users/:id/role`
  - `PUT /api/admin/madrichim/:id/status` (manual status update)
- [ ] Email notifications:
  - Profile validated/rejected
  - Job validated/rejected

**Napok 3-4: Frontend - Admin Dashboard**
- [ ] Admin layout (separate from user dashboard)
- [ ] Admin dashboard main page
  - Statistics cards
  - Pending validation counters
  - Recent activity feed
  - Quick action buttons
- [ ] Madrih validation page
  - Pending profiles list
  - Profile detail view (completeness checks)
  - Approve/Reject buttons
  - Rejection reason input
- [ ] Job validation page
  - Pending jobs list
  - Job detail review
  - Approve/Reject buttons
  - Rejection reason input

**Nap 5: Frontend - User Management & Stats**
- [ ] User management page
  - User list with filters (role, search)
  - Role update
  - Manual madrih status update
- [ ] Analytics/Stats page
  - Charts (registration trends, job categories)
  - Platform health metrics
  - Export PDF (optional, post-MVP)

**Deliverables:**
- ✅ Admin validation flows teljes
- ✅ User management
- ✅ Admin dashboard és statisztikák

---

## 7. Fázis 5: Testing, Polish & Launch (1.5 hét)

**Cél:** Testing, bugfixek, optimalizálás, deployment

### Hét 10-11: Testing & Launch Prep

**Napok 1-2: Testing**
- [ ] Manual testing minden user flow-ra
  - Madrih: Registration → Onboarding → Browse → Apply → Dashboard
  - Employer: Registration → Create Job → View Applicants → Accept → Rate
  - Admin: Validate Profile → Validate Job → Manage Users
- [ ] Cross-browser testing (Chrome, Firefox, Safari, Edge)
- [ ] Responsive testing (mobile, tablet, desktop)
- [ ] Accessibility testing (keyboard navigation, screen reader)
- [ ] Performance testing (load times, API response times)
- [ ] Bug tracking and fixing

**Napok 3-4: Polishing**
- [ ] UI/UX tweaks based on feedback
- [ ] Loading states refinement
- [ ] Error handling improvements
- [ ] Empty states everywhere
- [ ] Toast notifications consistency
- [ ] Form validation messages (Hungarian, user-friendly)
- [ ] SEO optimization (meta tags, sitemap)
- [ ] Analytics integration (Plausible/Umami)

**Nap 5: Deployment Setup**
- [ ] Environment variables production setup
- [ ] Vercel deployment (frontend)
  - Domain configuration
  - Environment variables
  - Preview deployments
- [ ] Railway/Render deployment (backend)
  - MariaDB provisioning
  - Environment variables
  - SSL certificates
- [ ] Cloudinary production setup
- [ ] Email service (production mode)
- [ ] OAuth production credentials (Google, Facebook)
- [ ] Database migration to production
- [ ] Seed data (MadrihSkill és CivilSkill) in production

**Napok 6-7: Beta Testing**
- [ ] Soft launch with small user group (10-20 madrichim, 5 employers)
- [ ] Feedback collection
  - User interviews
  - Surveys
  - Bug reports
- [ ] Iterative improvements
- [ ] Performance monitoring (Sentry for errors)

**Deliverables:**
- ✅ Bug-free MVP
- ✅ Deployed to production
- ✅ Beta testing feedback collected
- ✅ Documentation updated

---

## 8. Launch (Hét 12)

### Pre-Launch Checklist

**Technical:**
- [ ] All critical bugs fixed
- [ ] Performance optimized (< 2s page load)
- [ ] Database backed up
- [ ] Monitoring setup (Sentry, UptimeRobot)
- [ ] Error logging configured
- [ ] SSL certificates valid
- [ ] GDPR-compliant privacy policy
- [ ] Terms of Service published

**Content:**
- [ ] Landing page final review
- [ ] All Hungarian text reviewed (grammar, tone)
- [ ] Email templates tested
- [ ] Help/FAQ page (optional)

**Marketing:**
- [ ] Launch announcement ready (email, social media)
- [ ] Somer network notification
- [ ] Promo materials (graphics, videos)

### Launch Day

**Morning:**
- [ ] Final smoke test (production environment)
- [ ] Team standup meeting
- [ ] Monitoring dashboards ready

**Noon:**
- [ ] Public launch announcement
- [ ] Email to Somer network
- [ ] Social media posts

**Afternoon/Evening:**
- [ ] Monitor user registrations
- [ ] Watch for errors (Sentry)
- [ ] Respond to user feedback
- [ ] Hotfix any critical issues

### Post-Launch (First Week)

**Daily tasks:**
- [ ] Admin validation queue management
- [ ] User support (email, messages)
- [ ] Bug triage and fixes
- [ ] Monitor analytics (registrations, applications, ratings)

**End of Week 1:**
- [ ] Retrospective meeting
- [ ] Review metrics (KPIs)
- [ ] Gather user feedback
- [ ] Plan iteration 1 (post-MVP features)

---

## 9. Post-MVP Roadmap (3-6 hónap)

### Iteration 1 (Month 2-3): Enhancements

**Features:**
- [ ] In-app notifications (instead of only email)
- [ ] Advanced search (Elasticsearch or Algolia)
- [ ] Saved searches / Job alerts
- [ ] Madrih recommendations (AI matching)
- [ ] Employer ratings (mutual feedback)
- [ ] Calendar integration (Google Calendar sync)

**Technical:**
- [ ] Unit tests (critical functions)
- [ ] Integration tests (API endpoints)
- [ ] Performance optimization (caching, CDN)
- [ ] Database indexing improvements

### Iteration 2 (Month 4-5): Monetization

**Features:**
- [ ] Payment integration (Stripe)
- [ ] Job posting tiers (basic, featured, premium)
- [ ] Employer subscription plans
- [ ] Invoice generation

**Analytics:**
- [ ] Detailed analytics dashboard for admins
- [ ] Employer analytics (job performance)
- [ ] Madrih analytics (application success rate)

### Iteration 3 (Month 6+): Scale & Expand

**Features:**
- [ ] Mobile app (React Native)
- [ ] Team applications (multiple madrichim together)
- [ ] Contract generation (automated agreements)
- [ ] Public API (for third-party integrations)
- [ ] Multi-language support (English)

**Community:**
- [ ] Madrih forum / community features
- [ ] Success stories section
- [ ] Blog / Resources

---

## 10. Risk Management

### Potential Risks & Mitigations

**1. Low initial user adoption**
- **Risk:** Not enough madrichim or jobs on launch
- **Mitigation:** 
  - Pre-launch seeding (invite known madrichim)
  - Partner with Somer organizations for job postings
  - Offer incentives for early adopters

**2. Validation bottleneck**
- **Risk:** Admin can't keep up with validation requests
- **Mitigation:**
  - Designate multiple admins
  - Auto-validation for trusted users (later iteration)
  - Clear validation guidelines

**3. Technical issues on launch**
- **Risk:** Server crashes, bugs
- **Mitigation:**
  - Thorough testing (beta phase)
  - Staging environment
  - Monitoring and alerts
  - Rollback plan

**4. Seasonality**
- **Risk:** Summer peak (camps), winter low activity
- **Mitigation:**
  - Promote year-round jobs (tutoring, events)
  - Off-season campaigns
  - Build community engagement features

**5. Competition**
- **Risk:** Other job boards or direct hiring
- **Mitigation:**
  - Niche positioning (Jewish community specific)
  - Community trust (Somer brand)
  - Quality over quantity

---

## 11. Success Metrics & KPIs

### Week 1 Post-Launch
- **Registrations:** 50+ madrichim, 10+ employers
- **Job postings:** 20+ active jobs
- **Applications:** 50+ applications submitted
- **No critical bugs:** 0 P0 bugs

### Month 1
- **Registrations:** 150+ madrichim, 30+ employers
- **Active jobs:** 50+
- **Successful matches:** 20+ (accepted applications)
- **Avg rating:** 4.5+/5.0

### Month 3 (End of MVP period)
- **Registrations:** 300+ madrichim, 75+ employers
- **Active jobs:** 100+
- **Total applications:** 500+
- **Successful matches:** 100+
- **User retention:** 60% (monthly active users)
- **Platform satisfaction:** 4.0+/5.0 (survey)

---

## 12. Budget Estimation (MVP)

### Development Costs
- **1 Full-stack developer (11 weeks):** ~$15,000 - $30,000 (függően tapasztalattól)
  - Or 2 developers (frontend + backend) split
- **1 UX/UI designer (2 weeks full, reviews):** ~$2,000 - $4,000
- **PM/PO (part-time):** ~$2,000

**Total Development:** ~$19,000 - $36,000

### Infrastructure Costs (Monthly) - Azure + Cloudflare

**MVP (Első év - Azure kredit):**
| Szolgáltatás | Tier | Havi költség | Éves költség |
|--------------|------|--------------|--------------|
| **Cloudflare Pages** | Ingyenes | $0 | $0 |
| **Azure App Service** | Free → B1 | $0-13 | $0-156 |
| **Azure Database for MariaDB** | B1ms | $0 | $0 |
| **Cloudflare Images** | Ingyenes | $0 | $0 |
| **Azure Communication Services** | Email | $0-5 | $0-60 |
| **Strapi Users & Permissions** | Native | $0 | $0 |
| **Azure App Insights** | Ingyenes | $0 | $0 |
| **Domain + SSL** | - | - | $15 |
| **ÖSSZESEN (MVP)** | - | **$0-18** | **$15-231** |

**Fedezet:** 2000 USD Azure kredit/év (Visual Studio Subscription / Azure for Students / Galileo program)

**Hosszú távú (2. év):**
- Ha van Azure kredit: $0-18/hó
- Ha nincs: ~$25-40/hó ($300-480/év)
  - MariaDB B1ms: $12/hó
  - App Service B1: $13/hó
  - Email + egyéb: $0-15/hó

**Cloudflare vs Vercel:**
- Cloudflare Pages: Ingyenes, unlimited bandwidth
- Vercel: Ingyenes tier limitált, Pro $20/hó

### One-time Costs
- **Design assets:** $500 - $1,000 (ha szükséges)
- **Legal (ÁSZF, Privacy Policy):** $500 - $1,500 (ügyvéd)

### Total MVP Budget: ~$20,000 - $40,000 (dev + infra + legal)

---

## 13. Team Workflow & Tools

### Development Workflow
1. **Sprint planning** (2-week sprints)
   - Backlog grooming
   - Story estimation
   - Sprint commitment
2. **Daily standups** (15 min)
   - What did you do yesterday?
   - What will you do today?
   - Any blockers?
3. **Code review** (PR-based)
   - All changes via Pull Requests
   - Require 1 approval before merge
4. **Sprint demo** (end of sprint)
   - Show completed features to stakeholders
5. **Retrospective** (end of sprint)
   - What went well?
   - What can improve?

### Tools
- **Project management:** Jira or Linear
- **Design:** Figma
- **Code repository:** GitHub
- **Communication:** Slack
- **Documentation:** Notion
- **Monitoring:** Sentry (errors), UptimeRobot (uptime)
- **Analytics:** Plausible or Umami

---

## 14. Handoff & Maintenance Plan

### Post-Launch Maintenance (Ongoing)
- **Bug fixes:** Prioritize based on severity
- **User support:** Respond within 24h
- **Admin support:** Help with validations
- **Performance monitoring:** Weekly review
- **Security updates:** Monthly dependency updates
- **Backups:** Daily automated database backups

### Quarterly Reviews
- **Q1 (Month 3):** MVP assessment, iteration 1 planning
- **Q2 (Month 6):** Monetization launch, iteration 2 planning
- **Q3 (Month 9):** Scale planning, mobile app scoping
- **Q4 (Month 12):** Year review, long-term roadmap

---

## 15. Appendix: Sample Sprint Breakdown

### Sprint 1 (Hét 2-3): Setup + Auth
**Goals:** Infrastructure setup, authentication working

**User Stories:**
- As a developer, I want a running Strapi backend with MariaDB
- As a developer, I want Strapi authentication integrated
- As a user, I want to sign up and choose my role (madrih/employer)
- As a user, I want to see a landing page

**Tasks:**
1. Setup Strapi project
2. Configure MariaDB
3. Create User, Skill content types
4. Seed Skills data
5. Configure Strapi OAuth providers
6. Create landing page
7. Setup routing

**Definition of Done:**
- [ ] Backend running on localhost:1337
- [ ] Frontend running on localhost:5173
- [ ] User can register via Strapi (email or OAuth)
- [ ] Landing page visible

---

### Sprint 2 (Hét 4): Madrih Onboarding
**Goals:** Madrih can complete onboarding

**User Stories:**
- As a madrih, I want to complete a multi-step onboarding
- As a madrih, I want to upload a profile picture
- As a madrih, I want to add my training details
- As a madrih, I want to select my skills

**Tasks:**
1. Create Madrih content type in Strapi
2. Build onboarding wizard (5 steps)
3. Form validation (Zod)
4. Image upload (Cloudinary)
5. API: POST /api/madrichim/me
6. Success confirmation page

**Definition of Done:**
- [ ] Madrih can complete all 5 steps
- [ ] Profile saved to database
- [ ] Profile marked as "pending validation"

---

**End of Roadmap**

---

**Következő lépések:**
1. Stakeholder review és jóváhagyás
2. Team összeállítása
3. Sprint 1 megkezdése
4. Rendszeres kommunikáció és progress tracking

**Good luck with the launch! 🚀**
