# Strapi Built-in Features & Best Practices
## Madrih Job Board Platform

**Verzió:** 1.5  
**Dátum:** 2025-12-25

---

## 1. Áttekintés

Ez a dokumentum részletezi a Madrih Job Board platformban használt **Strapi CMS beépített funkciókat** és legjobb gyakorlatokat. A Strapi v4 számos kész megoldást kínál, amelyek jelentősen egyszerűsítik a fejlesztést.

---

## 2. Strapi Beépített Plugin-ek

### 2.1 Users & Permissions (RBAC)

**Dokumentáció:** https://docs.strapi.io/cms/features/users-permissions

**Funkciók:**
- Beépített szerepkör-alapú hozzáférés-kezelés (RBAC)
- JWT-based authentication (session management vagy legacy)
- OAuth providers (Google, Facebook, GitHub, Discord, stb.)
- Email-based registration és login
- Password reset flow
- Email confirmation
- Rate limiting beépítve
- Custom role-ok létrehozása admin panelből vagy programmatikusan

**Használat a projektben:**

```typescript
// Egyedi szerepkörök: Madrih, Employer, Dual, Admin
// Bootstrap script: src/bootstrap/roles.ts

export async function seedRoles(strapi: Strapi) {
  // 1. Madrih role
  let madrihRole = await strapi.query('plugin::users-permissions.role').findOne({
    where: { type: 'madrih' }
  });
  
  if (!madrihRole) {
    madrihRole = await strapi.query('plugin::users-permissions.role').create({
      data: {
        name: 'Madrih',
        description: 'Madrich felhasználói szerepkör',
        type: 'madrih'
      }
    });
    
    // Permissions hozzárendelése
    const permissions = [
      { action: 'find', subject: 'api::madrih.madrih' },
      { action: 'update', subject: 'api::madrih.madrih', conditions: [{ 'user.id': '$user.id' }] },
      // ... további jogosultságok
    ];
    
    await assignPermissionsToRole(strapi, madrihRole.id, permissions);
  }
}
```

**JWT Management Modes:**
- **Legacy mode:** Long-lived tokens (7 days default)
- **Refresh mode:** Short access tokens + refresh tokens (biztonságosabb)

```typescript
// config/plugins.ts
export default {
  'users-permissions': {
    config: {
      jwtManagement: 'refresh', // vagy 'legacy-support'
      sessions: {
        accessTokenLifespan: 604800, // 1 week
        maxRefreshTokenLifespan: 2592000, // 30 days
        idleRefreshTokenLifespan: 604800, // 7 days
        httpOnly: true, // HTTP-only cookies
        cookie: {
          name: 'strapi_up_refresh',
          sameSite: 'lax',
          path: '/',
          secure: true // production
        }
      }
    }
  }
};
```

**Rate Limiting:**
```typescript
// config/plugins.ts
'users-permissions': {
  config: {
    ratelimit: {
      enabled: true,
      interval: { min: 5 }, // 5 perc
      max: 5, // Max 5 request 5 percen belül
    }
  }
}
```

---

### 2.2 Media Library (Upload Plugin)

**Dokumentáció:** https://docs.strapi.io/cms/features/media-library

**Funkciók:**
- Beépített file upload és media management
- Támogatott file típusok: images, videos, documents
- Responsive images (különböző méretek automatikus generálása)
- Asset organization (folders, tags - ENTERPRISE)
- Media CDN integráció (Cloudflare Images, Cloudinary, AWS S3)
- Image optimization és transformation
- Private providers (signed URLs)

**Használat a projektben:**

```typescript
// config/plugins.ts - Cloudflare Images provider
export default {
  upload: {
    config: {
      provider: 'cloudflare-images',
      providerOptions: {
        accountId: process.env.CLOUDFLARE_ACCOUNT_ID,
        apiToken: process.env.CLOUDFLARE_API_TOKEN,
      },
      sizeLimit: 10 * 1024 * 1024, // 10 MB
      breakpoints: {
        xlarge: 1920,
        large: 1000,
        medium: 750,
        small: 500,
        xsmall: 64
      }
    }
  }
};
```

**Content Type-ban media field:**
```json
{
  "profilePicture": {
    "type": "media",
    "multiple": false,
    "allowedTypes": ["images"],
    "required": false
  },
  "images": {
    "type": "media",
    "multiple": true,
    "allowedTypes": ["images", "videos"]
  }
}
```

**Upload security:**
- File size limits
- MIME type filtering
- Virus scanning (custom middleware)
- Private access (signed URLs)

---

### 2.3 Internationalization (i18n)

**Dokumentáció:** https://docs.strapi.io/cms/features/internationalization

**Funkciók:**
- 500+ előre definiált locale támogatás
- Content-type szintű i18n bekapcsolás
- Field-level localization
- AI-powered translations (GROWTH+ plan - Strapi AI credits)
- Default locale beállítás
- Locale-specific permissions
- GraphQL és REST API locale parameter

**Használat a projektben:**

```typescript
// Content Type schema - i18n engedélyezése
{
  "pluginOptions": {
    "i18n": {
      "localized": true // Content type teljes lokalizáció
    }
  },
  "attributes": {
    "title": {
      "type": "string",
      "required": true,
      "pluginOptions": {
        "i18n": {
          "localized": true // Field-level lokalizáció
        }
      }
    },
    "description": {
      "type": "richtext",
      "pluginOptions": {
        "i18n": {
          "localized": true
        }
      }
    },
    "status": {
      "type": "enumeration",
      "enum": ["active", "inactive"],
      "pluginOptions": {
        "i18n": {
          "localized": false // Nem lokalizált field
        }
      }
    }
  }
}
```

**Locale management:**
- Admin panel: Settings → Internationalization
- Locales hozzáadása/törlése/szerkesztése
- Default locale beállítás
- AI translations bekapcsolás (GROWTH+)

**API használat:**
```typescript
// REST API - locale paraméter
GET /api/job-listings?locale=hu
GET /api/job-listings?locale=en

// GraphQL
query {
  jobListings(locale: "hu") {
    data {
      id
      attributes {
        title
        description
      }
    }
  }
}

// Document Service API
await strapi.documents('api::job-listing.job-listing').findMany({
  locale: 'hu'
});
```

**Frontend használat:**
- `react-i18next` frontend i18n
- Strapi i18n backend content lokalizációhoz
- Nyelvváltás: localStorage + URL paraméter

---

### 2.4 Email Plugin

**Dokumentáció:** https://docs.strapi.io/cms/features/email

**Funkciók:**
- Email küldés service-ből, controller-ből, lifecycle hook-ból
- Email template support (Lodash templates)
- Multiple providers (Sendgrid, Mailgun, Nodemailer, Azure Communication Services, stb.)
- Rate limiting
- Email testing admin panelből
- HTML és plain text email
- Attachments support

**Használat a projektben:**

```typescript
// config/plugins.ts - Azure Communication Services
export default {
  email: {
    config: {
      provider: 'nodemailer',
      providerOptions: {
        host: process.env.AZURE_COMM_SMTP_HOST,
        port: 587,
        secure: false,
        auth: {
          user: process.env.AZURE_COMM_USERNAME,
          pass: process.env.AZURE_COMM_PASSWORD,
        }
      },
      settings: {
        defaultFrom: 'no-reply@madrihjobboard.hu',
        defaultReplyTo: 'support@madrihjobboard.hu',
      },
      ratelimit: {
        enabled: true,
        interval: { min: 5 },
        max: 10
      }
    }
  }
};
```

**Email küldés példák:**

```typescript
// 1. Egyszerű email (controller/service)
await strapi.plugins['email'].services.email.send({
  to: user.email,
  from: 'no-reply@madrihjobboard.hu',
  subject: 'Új álláshirdetés',
  text: 'Új álláshirdetés érkezett!',
  html: '<h1>Új álláshirdetés érkezett!</h1>'
});

// 2. Template-based email
const emailTemplate = {
  subject: 'Üdv <%= user.firstName %>!',
  text: `Köszönjük a regisztrációt, <%= user.firstName %>!
    Email címed: <%= user.email %>`,
  html: `<h1>Üdv <%= user.firstName %>!</h1>
    <p>Email: <%= user.email %></p>`
};

await strapi.plugins['email'].services.email.sendTemplatedEmail(
  {
    to: user.email
  },
  emailTemplate,
  {
    user: { firstName: user.firstName, email: user.email }
  }
);

// 3. Lifecycle hook email (Application created)
// src/api/application/content-types/application/lifecycles.ts
export default {
  async afterCreate(event) {
    const { result } = event;
    
    await strapi.plugin('email').service('email').send({
      to: result.jobListing.employer.user.email,
      subject: 'Új jelentkezés érkezett',
      html: `<p>Új jelentkezés: ${result.madrih.firstName} ${result.madrih.lastName}</p>`
    });
  }
};
```

**Email sablonok (Users & Permissions):**
- Email confirmation template
- Password reset template
- Settings → Users & Permissions plugin → Email templates

---

### 2.5 Content Manager

**Dokumentáció:** https://docs.strapi.io/cms/features/content-manager

**Funkciók:**
- WYSIWYG beépített UI minden content type-hoz
- List view (filter, sort, search, bulk actions)
- Edit view (form fields, relations, media, components, dynamic zones)
- Draft & Publish workflow
- Clone entry
- Bulk publish/unpublish/delete
- Custom fields support
- Relational fields UI
- Component és Dynamic Zone management

**Használat a projektben:**
- Madrih profiles: validáció, státusz módosítás
- Job listings: hirdetés jóváhagyás, moderálás
- Applications: jelentkezések státusz kezelése
- Admin felhasználók: minden content type kezelése

**Configure displayed fields:**
```typescript
// src/api/madrih/content-types/madrih/schema.json
{
  "options": {
    "draftAndPublish": false // Nincs draft/publish
  },
  "pluginOptions": {
    "content-manager": {
      "visible": true // Content Manager-ben látható
    }
  }
}
```

---

### 2.6 Custom Fields

**Dokumentáció:** https://docs.strapi.io/cms/features/custom-fields

**Funkciók:**
- Egyedi field típusok létrehozása
- Admin panel integráció
- Custom validation
- Custom formatting
- Frontend és backend logika

**Példa custom field (Color Picker):**

```typescript
// src/plugins/color-picker/admin/src/index.tsx
import { prefixPluginTranslations } from '@strapi/helper-plugin';

export default {
  register(app) {
    app.customFields.register({
      name: 'color-picker',
      pluginId: 'color-picker',
      type: 'string',
      intlLabel: {
        id: 'color-picker.label',
        defaultMessage: 'Color',
      },
      intlDescription: {
        id: 'color-picker.description',
        defaultMessage: 'Select a color',
      },
      icon: PaintBucket, // icon component
      components: {
        Input: async () => import('./Input'), // Custom input component
      },
      options: {
        base: {
          regex: /^#([A-Fa-f0-9]{6}|[A-Fa-f0-9]{3})$/,
        },
        advanced: [
          {
            sectionTitle: {
              id: 'global.settings',
              defaultMessage: 'Settings',
            },
            items: [
              {
                name: 'required',
                type: 'checkbox',
                intlLabel: {
                  id: 'form.attribute.item.requiredField',
                  defaultMessage: 'Required field',
                },
              },
            ],
          },
        ],
      },
    });
  },
};
```

**Használat content type-ban:**
```json
{
  "brandColor": {
    "type": "customField",
    "customField": "plugin::color-picker.color"
  }
}
```

---

## 3. Lifecycle Hooks

**Dokumentáció:** https://docs.strapi.io/cms/backend-customization/models#lifecycle-hooks

**Elérhető hook-ok:**
- `beforeCreate`, `afterCreate`
- `beforeUpdate`, `afterUpdate`
- `beforeDelete`, `afterDelete`
- `beforeCreateMany`, `afterCreateMany`
- `beforeUpdateMany`, `afterUpdateMany`
- `beforeDeleteMany`, `afterDeleteMany`
- `beforeFindOne`, `afterFindOne`
- `beforeFindMany`, `afterFindMany`

**Használat a projektben:**

```typescript
// src/api/job-listing/content-types/job-listing/lifecycles.ts
export default {
  // Automatic expiration date calculation
  async beforeCreate(event) {
    const { data } = event.params;
    const employer = await strapi.documents('api::employer.employer').findOne({
      documentId: data.employer
    });
    
    const daysVisible = employer.tier === 'premium' ? 60 : 30;
    data.expiresAt = new Date(Date.now() + daysVisible * 24 * 60 * 60 * 1000);
  },
  
  // Email notification after job approval
  async afterUpdate(event) {
    const { result, params } = event;
    
    if (params.data.status === 'active' && result.status !== params.data.status) {
      await strapi.plugin('email').service('email').send({
        to: result.employer.user.email,
        subject: 'Hirdetésed jóváhagyva',
        html: `<p>A hirdetésed (${result.title}) aktív.</p>`
      });
    }
  },
  
  // Automatic status update on expiration
  async beforeFindMany(event) {
    const now = new Date();
    await strapi.db.query('api::job-listing.job-listing').updateMany({
      where: {
        expiresAt: { $lt: now },
        status: 'active'
      },
      data: {
        status: 'expired'
      }
    });
  }
};
```

**Madrih profile auto-transition (Veteran temp → Veteran):**
```typescript
// src/api/madrih/content-types/madrih/lifecycles.ts
export default {
  async beforeFindMany(event) {
    const twoMonthsAgo = new Date();
    twoMonthsAgo.setMonth(twoMonthsAgo.getMonth() - 2);
    
    await strapi.db.query('api::madrih.madrih').updateMany({
      where: {
        status: 'veteran-temp',
        lastStatusUpdate: { $lt: twoMonthsAgo }
      },
      data: {
        status: 'veteran',
        lastStatusUpdate: new Date()
      }
    });
  }
};
```

---

## 4. Webhooks

**Dokumentáció:** https://docs.strapi.io/cms/backend-customization/webhooks

**Elérhető events:**
- `entry.create`, `entry.update`, `entry.delete`
- `entry.publish`, `entry.unpublish` (Draft & Publish esetén)
- `media.create`, `media.update`, `media.delete`
- `review-workflows.updateEntryStage` (ENTERPRISE)
- `releases.publish` (GROWTH+)

**Konfigurálás:**

```typescript
// config/server.ts
export default {
  webhooks: {
    defaultHeaders: {
      'Authorization': `Bearer ${process.env.WEBHOOK_SECRET}`,
      'X-Webhook-Source': 'madrich-job-board'
    }
  }
};
```

**Admin panel:**
- Settings → Webhooks
- URL beállítás
- Events kiválasztása
- Custom headers
- Test webhook

**Használat a projektben (példa):**

1. **Frontend revalidation (Next.js ISR):**
```typescript
// Webhook URL: https://madrichjobboard.hu/api/revalidate
// Event: entry.publish (Job Listing)

// Next.js API route
export default async function handler(req, res) {
  const { event, model, entry } = req.body;
  
  if (event === 'entry.publish' && model === 'job-listing') {
    await res.revalidate(`/jobs/${entry.id}`);
    await res.revalidate('/jobs');
    return res.json({ revalidated: true });
  }
  
  return res.status(400).json({ revalidated: false });
}
```

2. **External service notification (Analytics, Slack, Discord):**
```typescript
// Webhook URL: https://hooks.slack.com/services/...
// Event: entry.create (Application)

// Slack webhook automatikusan fogadja és megjeleníti
```

---

## 5. Draft & Publish

**Dokumentáció:** https://docs.strapi.io/cms/features/draft-and-publish

**Funkciók:**
- Draft és Published state külön kezelése
- Preview draft content
- Publish/Unpublish műveletek
- `publishedAt` field automatikus kezelése
- API filter: only published content by default

**Használat a projektben:**

```json
// Content Type schema
{
  "options": {
    "draftAndPublish": true // Bekapcsolás
  }
}
```

**API filtering:**
```typescript
// Csak published content (default)
GET /api/job-listings

// Draft content is (admin only)
GET /api/job-listings?publicationState=preview

// Document Service API
await strapi.documents('api::job-listing.job-listing').findMany({
  status: 'draft' // vagy 'published'
});
```

**Lifecycle hooks:**
```typescript
export default {
  async afterPublish(event) {
    const { result } = event;
    // Email notification on publish
  },
  
  async afterUnpublish(event) {
    const { result } = event;
    // Log unpublish action
  }
};
```

---

## 6. Admin Panel Customization

**Dokumentáció:** https://docs.strapi.io/cms/admin-panel-customization

**Funkciók:**
- Custom Admin Panel logo és branding
- Custom Admin Panel pages
- Custom fields admin UI
- Admin panel webpack config
- Admin panel translations
- Menu customization

**Logo csere:**
```typescript
// config/admin.ts
export default {
  config: {
    locales: ['hu', 'en'],
    auth: {
      logo: './extensions/logo.png' // Custom logo
    },
    menu: {
      logo: './extensions/logo-menu.png' // Menu logo
    },
    head: {
      favicon: './extensions/favicon.ico'
    },
    theme: {
      light: {
        colors: {
          primary600: '#0066CC', // Custom brand color
          primary700: '#005BB3'
        }
      }
    }
  }
};
```

---

## 7. Advanced Features (ENTERPRISE / GROWTH)

### 7.1 Review Workflows (ENTERPRISE)

- Multi-stage content review process
- Stage-based permissions
- Review comments
- Approval flows
- Webhook events

### 7.2 Releases (GROWTH+)

- Scheduled content publishing
- Bundled content releases
- Release calendar
- Webhook on release publish

### 7.3 Audit Logs (ENTERPRISE)

- Track all admin actions
- User activity monitoring
- Data change history
- Compliance reports

### 7.4 SSO (ENTERPRISE)

- Single Sign-On integráció
- SAML/OAuth providers
- Azure AD, Google Workspace, Okta support

---

## 8. Best Practices

### 8.1 Performance Optimization

1. **Database indexing:**
```typescript
// src/api/job-listing/content-types/job-listing/schema.json
{
  "attributes": {
    "status": {
      "type": "enumeration",
      "enum": ["draft", "active", "expired"],
      "index": true // Index for faster queries
    },
    "expiresAt": {
      "type": "datetime",
      "index": true
    }
  }
}
```

2. **Populate strategy:**
```typescript
// Rossz: Over-fetching
const jobs = await strapi.documents('api::job-listing.job-listing').findMany({
  populate: '*' // MINDEN relation - LASSÚ
});

// Jó: Selective population
const jobs = await strapi.documents('api::job-listing.job-listing').findMany({
  populate: {
    employer: {
      fields: ['companyName', 'type'],
      populate: {
        user: {
          fields: ['email']
        }
      }
    },
    requiredSkills: {
      fields: ['name']
    }
  }
});
```

3. **Caching:**
```typescript
// REST API caching headers
export default {
  async find(ctx) {
    ctx.set('Cache-Control', 'public, max-age=300'); // 5 min cache
    return await super.find(ctx);
  }
};
```

### 8.2 Security

1. **API Rate Limiting:**
```typescript
// config/middlewares.ts
export default [
  {
    name: 'strapi::ratelimit',
    config: {
      interval: { min: 5 },
      max: 100,
      prefixKey: 'madrich-job-board:'
    }
  }
];
```

2. **CORS configuration:**
```typescript
// config/middlewares.ts
export default [
  {
    name: 'strapi::cors',
    config: {
      origin: [
        process.env.FRONTEND_URL,
        'https://madrichjobboard.hu'
      ],
      headers: ['Content-Type', 'Authorization']
    }
  }
];
```

3. **Content Security Policy:**
```typescript
// config/middlewares.ts
{
  name: 'strapi::security',
  config: {
    contentSecurityPolicy: {
      directives: {
        'default-src': ["'self'"],
        'img-src': ["'self'", 'data:', 'blob:', 'imagedelivery.net'], // Cloudflare Images
        'media-src': ["'self'", 'data:', 'blob:'],
        'script-src': ["'self'", "'unsafe-inline'"],
        'style-src': ["'self'", "'unsafe-inline'"],
        'font-src': ["'self'", 'data:']
      }
    }
  }
}
```

### 8.3 Code Organization

```
backend/
├── config/
│   ├── admin.ts           # Admin panel config
│   ├── api.ts             # REST/GraphQL config
│   ├── database.ts        # DB connection
│   ├── middlewares.ts     # Global middlewares
│   ├── plugins.ts         # Plugins (email, upload, i18n, stb.)
│   └── server.ts          # Server config
├── src/
│   ├── api/               # Content Types
│   │   ├── madrih/
│   │   ├── employer/
│   │   ├── job-listing/
│   │   └── application/
│   ├── bootstrap/         # Bootstrap scripts (roles, skills seed)
│   │   └── roles.ts
│   ├── extensions/        # Core extensions
│   │   └── users-permissions/
│   ├── middlewares/       # Custom middlewares
│   │   ├── clerk-auth.ts
│   │   └── role-check.ts
│   └── index.ts           # Entry point (bootstrap hook)
└── types/                 # TypeScript types
```

---

## 9. Összegzés: Használt Strapi Features

| Feature | Használat | Státusz |
|---------|-----------|---------|
| **Users & Permissions** | Madrih, Employer, Dual, Admin role-ok | ✅ Használjuk |
| **Media Library** | Profil képek, állás hirdetés képek (Cloudflare Images) | ✅ Használjuk |
| **i18n** | Magyar (default), Angol (+ további nyelvek admin által) | ✅ Használjuk |
| **Email Plugin** | Registration, password reset, notifications (Azure Comm Services) | ✅ Használjuk |
| **Content Manager** | Admin UI minden content type-hoz | ✅ Beépített |
| **Lifecycle Hooks** | Job expiration, veteran transition, email notifications | ✅ Használjuk |
| **Webhooks** | Frontend revalidation (Next.js ISR), analytics | 🟡 Opcionális |
| **Custom Fields** | Opcionális (pl. geolocation, color picker) | 🟡 Nem szükséges MVP-hez |
| **Draft & Publish** | Nem használjuk (job listings mindig reviewed) | ❌ Kikapcsolva |
| **Review Workflows** | ENTERPRISE feature - nem szükséges | ❌ Nem használjuk |
| **Releases** | GROWTH+ feature - nem szükséges | ❌ Nem használjuk |
| **Audit Logs** | ENTERPRISE feature - opcionális | ❌ Nem használjuk |
| **SSO** | ENTERPRISE feature - OAuth providers helyett Clerk | ❌ Nem használjuk |

---

## 10. További Források

- **Strapi Documentation:** https://docs.strapi.io/
- **Strapi Marketplace:** https://market.strapi.io/
- **Strapi GitHub:** https://github.com/strapi/strapi
- **Strapi Discord:** https://discord.strapi.io/
- **Clerk + Strapi integráció:** https://clerk.com/docs/integrations/strapi

