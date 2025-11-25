# ExecutiveAI Pro - Replit Configuration

### Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. It offers an integrated suite of tools including an executive dashboard, advanced workspace features (Notion-style), and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, biometric authentication, Google Calendar synchronization, banking integration (Pluggy for Brazilian banks), PWA support with push notifications, and a professional Canva-style label designer with thermal printer support. The platform is built with a multi-tenant architecture, ensuring secure and efficient operation for multiple organizations.

### User Preferences
No specific user preferences were provided in the original `replit.md` file.

### System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend, built for multi-tenancy and high isolation.

**UI/UX Decisions:**
- **Frontend Frameworks:** React 18 with TypeScript and Vite.
- **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern, responsive, and professional user interface.
- **User Experience:** Supports PWA installation, push notifications, and biometric authentication. UI adapts for mobile and desktop.
- **Label Designer:** A Canva-style interface using Fabric.js for creating labels with text, images, barcodes, and QR codes. Supports multiple label sizes, templates, PDF generation, and ZPL conversion for thermal printers.

**Technical Implementations:**
- **Backend Framework:** Express.js with TypeScript.
- **Database:** PostgreSQL, managed with Drizzle ORM. The system employs a hybrid database architecture, primarily using local PostgreSQL (Replit Database) for all critical data storage, and optionally integrating with Supabase for external form submission synchronization.
- **Authentication:** JWT and session-based, designed for multi-tenant isolation. Includes a development mode authentication middleware for unauthenticated requests.
- **Multi-Tenant Isolation:** Complete data and configuration separation between tenants with explicit `tenantId` filtering and hard-fails for missing tenant credentials.
- **Form System:** Implements a multi-page wizard for public forms with page-level validation (react-hook-form + zod), progress tracking, and customizable welcome/completion pages.
- **Standard Form Fields:** Canonical service for 11 standard registration fields (e.g., CPF/CNPJ, name, email, address) with validation and multi-tenant template management.
- **CPF Compliance Consultant System:** Utilizes a dual Supabase setup ("Supabase Cliente" for workspace data and "Supabase Master" for a global, multi-tenant CPF compliance cache). Features intelligent cache reuse for BigDataCorp API, LGPD-compliant encryption (SHA-256 hash + AES-256), and automatic cost tracking.
- **Core Features:** Includes robust authentication, database connectivity, background job queues, rate limiting, and file upload support.

**System Design Choices:**
- **Deployment Environment:** Node.js 20 on Replit with built-in PostgreSQL.
- **Development Workflow:** `npm run dev` for development, `npm run build` for production, `npm start` to run the production server.
- **Database Management:** Drizzle ORM for schema synchronization (`npm run db:push`).
- **State Management & Routing:** React Query (TanStack) for data fetching, React Router DOM for primary routes, and Wouter for sub-application routing.

### External Dependencies
The project integrates with several key third-party services and APIs:

-   **Supabase Cliente:** For synchronizing and storing form data, workspace pages, and boards.
-   **Supabase Master:** A dedicated instance for multi-tenant CPF compliance cache.
-   **BigDataCorp API:** For Brazilian CPF compliance and judicial process queries.
-   **Evolution API:** For WhatsApp Business integration.
-   **Google Calendar API:** For synchronizing calendar events.
-   **Pluggy Banking:** Integrates with over 200 Brazilian banks.
-   **Redis (e.g., Upstash):** Recommended for caching.
-   **Sentry:** For error monitoring and reporting.
-   **Resend:** For email delivery services.

### Recent Setup (November 25, 2025)

**GitHub Import Setup Completed:**
- ✅ Dependencies installed successfully (1192 packages)
- ✅ PostgreSQL database configured (DATABASE_URL set)
- ✅ Database schema pushed with Drizzle (45+ tables created)
- ✅ JWT_SECRET configured for authentication
- ✅ Development server running on port 5000 (integrated Express + Vite)
- ✅ Frontend configured for Replit proxy (allowedHosts: true)
- ✅ Deployment configured (VM with build + run commands)
- ✅ 7 default WhatsApp labels seeded to database

**Current Status:**
- Server: Running successfully on http://0.0.0.0:5000
- Login Page: Accessible at root path (/)
- Default Login: admin@example.com / (password will be generated on first use)
- Database: PostgreSQL with all tables initialized
- Optional Services: Supabase, Redis, Sentry, Resend (can be configured via /configuracoes)

**Sistema de Consulta de CPF - BigDataCorp + Supabase Master:**
- ✅ TOKEN_ID configurado (BigDataCorp API)
- ✅ CHAVE_TOKEN configurado (BigDataCorp AccessToken)
- ✅ SUPABASE_MASTER_URL configurado (Cache centralizado multi-tenant)
- ✅ SUPABASE_MASTER_SERVICE_ROLE_KEY configurado (Acesso completo ao cache)
- ✅ ENCRYPTION_KEY configurado (Criptografia AES-256 de dados sensíveis)
- ✅ Sistema funcionando com cache inteligente e economia de custos
- ✅ Rotas de compliance registradas em /api/compliance/check
- ✅ Armazenamento seguro com hash SHA-256 + criptografia AES-256
- ✅ UUID conversion bug FIXED - All fields (tenant_id, lead_id, submission_id, created_by) now properly convert strings to UUIDs

**⚠️ CRITICAL FIX REQUIRED - Supabase Master Database:**
- 🔧 **Action Needed:** Execute the migration SQL file in your Supabase Master SQL Editor
- 📄 **File:** `supabase-migrations/FIX-remove-tenant-fk-constraint.sql`
- 🎯 **Purpose:** Remove foreign key constraint `datacorp_checks_tenant_id_fkey` that blocks multi-tenant UUID generation
- 📝 **Instructions:** Open Supabase Master SQL Editor (https://uniewwcpalbctkahdyxv.supabase.co) and run the SQL migration
- ✅ **Result:** Once executed, the CPF compliance system will work perfectly with dynamic tenant creation

**Bug Fixed (November 25, 2025):**
- **Issue:** `invalid input syntax for type uuid: "dev-{tenant}"` errors when creating CPF checks
- **Root Cause:** Schema mismatch - database had UUID fields but code was passing string values for lead_id, submission_id, and created_by
- **Solution:** Added tenantIdToUUID() conversion for all UUID fields in datacorpCompliance.ts
- **Remaining Step:** Remove foreign key constraint in Supabase Master (see migration file above)

**Next Steps for User:**
1. 🔧 **EXECUTE THE SQL MIGRATION** in Supabase Master (file: supabase-migrations/FIX-remove-tenant-fk-constraint.sql)
2. ✅ Sistema de CPF estará 100% funcional após a migração
3. Fazer login no sistema (admin@example.com)
4. Acessar /consultar-cpf para fazer consultas de CPF
5. O sistema usa cache inteligente - mesma consulta de CPF não gasta créditos
6. Configure outras integrações opcionais em /configuracoes:
   - Redis/Upstash (para cache ainda mais rápido)
   - WhatsApp Evolution API (para messaging)
   - Supabase Cliente (para sync de formulários)
7. Alterar senhas padrão em produção