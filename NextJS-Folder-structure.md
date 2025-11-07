## 🧭 Project Structure Overview

Epicourier follows a **Next.js App Router** architecture, integrating **FastAPI** (backend) and **Supabase** (database) to deliver a full-stack, data-driven meal planning experience.

```
.
├── app/                # Main application directory (Next.js App Router)
│   ├── api/            # Server-side API routes (Next.js Route Handlers)
│   │   ├── recipes/, ingredients/, tags/, users/ – CRUD endpoints
│   │   ├── recommendations/ – AI-generated meal plans (Gemini + embeddings)
│   │   ├── calendar/, events/ – Meal scheduling and event logging
│   │   └── recommender/ – Core recommendation pipeline interface
│   ├── dashboard/      # Authenticated user area
│   │   ├── calendar/   # Interactive meal calendar (logging UI)
│   │   ├── recipes/    # Recipe management and detail pages
│   │   └── recommender/# Personalized meal recommendation interface
│   ├── signin/, signup/ # Auth pages (Supabase Auth integration)
│   ├── onboarding/      # Initial setup flow for new users
│   ├── layout.tsx       # Global layout wrapper
│   └── page.tsx         # Landing page entry point
│
├── components/          # Reusable UI components
│   ├── landing/         # Landing page sections (Hero, Features, FAQ, etc.)
│   ├── sidebar/         # Dashboard sidebar component
│   └── ui/              # Shared UI elements (Button, Card, Modal, etc.)
│
├── hooks/               # Custom React hooks (toast, mobile view, recipe utils)
├── lib/                 # Core utilities and Supabase clients
├── utils/supabase/      # Server/client wrappers for Supabase integration
├── styles/              # Global styles and Tailwind configuration
├── types/               # TypeScript type definitions
└── assets/              # Static images (mockups, hero visuals, etc.)
```

### 🔍 Key Highlights

* **`app/api/recommendations/route.ts`** — Entry point for AI meal recommendations using Gemini and sentence-transformer embeddings.
* **`app/dashboard/calendar/`** — Displays the user’s meal calendar with “Mark as Eaten” logging.
* **`lib/supabaseClient.ts` / `lib/supabaseServer.ts`** — Client and server-side Supabase interfaces.
* **`components/ui/`** — Core reusable UI primitives following shadcn/ui conventions.
* **`middleware.ts`** — Protects authenticated routes and handles Supabase session management.
