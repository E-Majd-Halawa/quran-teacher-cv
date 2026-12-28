# Quran Teacher CV — موقع السيرة الذاتية لمعلّم قرآن

A bilingual (Arabic RTL / English LTR) dynamic CV & portfolio website for a
Quran teacher, with dark mode and all content driven from a single data file.
موقع سيرة ذاتية إلكترونية ثنائي اللغة مع وضع ليلي، ومحتواه كامل من ملف بيانات واحد.

## Structure
| Part | Stack | Folder |
|---|---|---|
| Frontend | React 18 + Vite + Tailwind CSS + Framer Motion | `frontend/` |
| Backend | NestJS 10 + Prisma + JWT + Swagger | `backend/` |

## Run locally
```bash
# Frontend
cd frontend
npm install
npm run dev        # http://localhost:5173

# Backend
cd backend
npm install
npx prisma generate
npm run start:dev
```

## Editing the CV
All content (name, photo, bio, specialties, certificates, experience,
statistics, testimonials, contact links) lives in one file:
`frontend/src/data/teacher.js` — every text field is `{ ar: '...', en: '...' }`.
Fixed UI copy lives in `frontend/src/data/translations.js`.
Full details: [frontend/README.md](frontend/README.md).
