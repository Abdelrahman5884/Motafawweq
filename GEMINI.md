# GEMINI Project Reference — Motafawweq

## 1. Project Overview
Motafawweq is an all-in-one educational platform (EdTech / LMS) built for students, teachers, educational centers, and parents. It features course and lesson management, smart video lectures, exams, homework grading, attendance tracking, gamified leagues, certificates, and teacher financial payouts.

## 2. Tech Stack
- **Frontend**: React 19 (`react`, `react-dom`), Vite 8, React Router v7 (`react-router-dom`), Lucide React (`lucide-react`), Oxlint linter, Vanilla CSS with custom responsive and utility layers.
- **Backend**: PHP 8.2+, Laravel 12, Laravel Sanctum (Bearer Token authentication), Eloquent ORM, AWS S3 Flysystem.
- **Database**: SQLite (local development) / MySQL (production ready).
- **Tooling & Testing**: Concurrently, PHPUnit 11, Laravel Pint, Oxlint.

## 3. Directory Structure
```
Motafawweq/
├── GEMINI.md                    # Project context & architecture reference for AI agents
├── Motafawweq/                  # Frontend Single Page Application (React + Vite)
│   ├── public/                  # Static assets & public icons
│   ├── src/                     # React source code
│   │   ├── assets/              # Static media & images
│   │   ├── components/          # Reusable UI widgets (layout, common, search, etc.)
│   │   ├── constants/           # App-wide constants & storage keys
│   │   ├── context/             # React Context providers (Auth, Lang, Theme, etc.)
│   │   ├── features/            # Role-specific modules & sub-components
│   │   ├── hooks/               # Custom React hooks
│   │   ├── services/            # API client layer & storage services
│   │   ├── styles/              # Global CSS, utilities, theme, and responsive styles
│   │   ├── utils/               # Helper utilities & exporters
│   │   └── views/               # Page views grouped by role (admin, teacher, student, center, parent, public)
│   ├── index.html               # Frontend HTML root
│   ├── package.json             # Frontend dependencies & scripts
│   └── vite.config.js           # Vite configuration
└── Motafawweq-backend/          # Backend REST API (Laravel 12)
    ├── app/                     # Core backend application
    │   ├── Http/Controllers/   # API Controllers (V1 partitioned by domain: Auth, Teacher, Student, etc.)
    │   ├── Models/              # Eloquent database models
    │   └── Traits/              # Reusable traits (ApiResponse, HasSecurityAudit)
    ├── database/                # Migrations, seeders, and model factories
    ├── routes/                  # API and console routes (api.php, console.php)
    ├── config/                  # Laravel framework configurations
    └── composer.json            # Backend PHP dependencies & scripts
```

## 4. Key Files & Important Locations
- **Frontend Routing**: [App.jsx](file:///c:/Users/NV/Motafawweq/Motafawweq/src/App.jsx) (defines all role-based protected routes).
- **Backend API Routes**: [api.php](file:///c:/Users/NV/Motafawweq/Motafawweq-backend/routes/api.php) (all `/api/v1/...` endpoints).
- **API Client & Auth Layer**: [api.js](file:///c:/Users/NV/Motafawweq/Motafawweq/src/services/api.js) (Bearer token injection, error handling, session/refresh).
- **Authentication State**: [AuthContext.jsx](file:///c:/Users/NV/Motafawweq/Motafawweq/src/context/AuthContext.jsx).
- **Payment & Financials**:
  - *Frontend Views*: `Motafawweq/src/views/teacher/TeacherFinancials.jsx`, `TeacherBillingView.jsx`, `student/StudentBillingView.jsx`, `center/CenterFinancialsView.jsx`.
  - *Backend Controllers*: `Motafawweq-backend/app/Http/Controllers/Api/V1/Teacher/` (`TeacherFinancialController.php`, `TeacherBillingController.php`, `TeacherPayoutAccountController.php`) & `Api/V1/Student/StudentBillingController.php`.
  - *Payment Models*: `StudentDirectPayment.php`, `TeacherPayoutAccount.php`, `TeacherInvoice.php`, `TeacherSubscription.php`, `DiscountCoupon.php`.
- **Student Security & Portal Backend**:
  - *Access Control & Traits*: `StudentAccessService.php`, `BelongsToStudent.php`, `BaseStudentPolicy.php`, `EnsureIdempotency.php`.
  - *Controllers*: `Motafawweq-backend/app/Http/Controllers/Api/V1/Student/` (`StudentDashboardController`, `StudentProfileController`, `StudentGroupScheduleController`, `StudentCourseLessonController`, `StudentExamTakingController`, `StudentHomeworkController`, `StudentGamificationController`, `StudentBillingController`).
  - *Models*: `StudentProfile.php`, `StudentStudySession.php`, `StudentLessonProgress.php`, `StudentLessonNote.php`, `StudentXpLedger.php`.
- **Database Models**: [app/Models/](file:///c:/Users/NV/Motafawweq/Motafawweq-backend/app/Models/) (`User.php`, `Course.php`, `Lesson.php`, `Exam.php`, `StudyGroup.php`, `CourseLeague.php`, etc.).

## 5. Development & Testing Commands
### Frontend (`cd Motafawweq`)
- **Dev Server**: `npm run dev` (starts Vite on http://localhost:5173)
- **Production Build**: `npm run build`
- **Linting**: `npm run lint`

### Backend (`cd Motafawweq-backend`)
- **Dev Server**: `php artisan serve` (serves API on http://localhost:8000)
- **Database Migrations**: `php artisan migrate`
- **Run Tests**: `php artisan test` (or `composer test`)
- **Code Style Fix**: `vendor/bin/pint`

## 6. Code Style & Architectural Patterns
- **Frontend**:
  - Components: PascalCase `.jsx` files (e.g., `TeacherDashboard.jsx`).
  - Services / Utilities: camelCase `.js` files (e.g., `api.js`, `storageService.js`).
  - Role-based modularization: Views and features partitioned by user role (`student`, `teacher`, `center`, `parent`, `admin`, `public`).
  - **Shared Pagination & Filter Base**: Always reuse the canonical `<Pagination />` (`Motafawweq/src/components/common/Pagination.jsx`), `<FilterToolbar />` (`Motafawweq/src/components/common/FilterToolbar.jsx`), and `<PageHeader />` (`Motafawweq/src/components/common/PageHeader.jsx`) from `../../components/common` whenever a list/catalog page needs search, filters, headers, or pagination; never build one-off toolbars or pagination controls from scratch.
  - Direction & Localization: Bilingual (Arabic/English) with RTL-aware layouts managed via `LanguageContext`.
- **Backend**:
  - PSR-12 standard, clean controller-model separation with single-responsibility endpoints.
  - Standardized JSON responses through `BaseApiController` and `ApiResponse` trait (`status`, `message`, `data`, `errors`).
  - API versioning under `/api/v1/`.

## 7. Strict Guardrails & Warnings
- **NEVER modify or read heavy generated directories**:
  - `Motafawweq/node_modules/`
  - `Motafawweq/dist/`
  - `Motafawweq-backend/vendor/`
  - `Motafawweq-backend/storage/` (logs, cache, sessions)
- **NEVER edit or expose environment secret files**:
  - `Motafawweq-backend/.env` (contains DB credentials, app keys, and mail/S3 secrets). Always refer to `.env.example` instead.
- **DO NOT commit local SQLite databases** (`Motafawweq-backend/database/*.sqlite*`).

For a compressed overview of the codebase, read project-map.md first instead of opening many files. Regenerate it with: npx repomix --compress --style markdown -o project-map.md
