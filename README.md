<div align="center">

<img src="docs/images/cover.webp" width="100%" alt="EduPro Owner Console cover with a sample of its code">

# EduPro Owner Console

**Institutions, subscriptions, invoices, plans and custom domains in one place**

<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
<img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
<img src="https://img.shields.io/badge/Redux-764ABC?style=flat-square&logo=redux&logoColor=white" alt="Redux">
<img src="https://img.shields.io/badge/Framer%20Motion-0055FF?style=flat-square&logo=framer&logoColor=white" alt="Framer Motion">

<a href="https://github.com/imamhossenbu/lms-backend"><b>lms-backend</b></a> &nbsp;·&nbsp; <a href="https://github.com/imamhossenbu/lms-admin-panel"><b>lms-admin-panel</b></a> &nbsp;·&nbsp; <a href="https://github.com/imamhossenbu/lms-academy-site"><b>lms-academy-site</b></a> &nbsp;·&nbsp; <a href="https://github.com/imamhossenbu/lms-website"><b>lms-website</b></a>

</div>

---

Platform-owner app for the EduPro multi-tenant LMS: institutions, subscriptions, invoices, plans & pricing, custom domains and console settings.
It is separate from the institution admin panel (`lms-admin-panel`), which every subscribed institution uses at `<slug>.edupro.com` or its own domain.

## Run

```bash
npm install
cp .env.example .env.local   # NEXT_PUBLIC_ADMIN_PANEL_URL (default http://localhost:3000)
npm run dev                  # http://localhost:3001
```

Mock sign-in: `imam.adsfixter@gmail.com` / `owner123`.

## Notes

- **Mock data:** everything is stored in this browser's localStorage (`edupro_saas_v1`, `edupro_console_settings_v1`). The admin panel runs on a different origin, so it keeps its own copy of the same seed. Institutions created through `/signup` in the panel only show up here once the backend exists.
- **Opening the admin panel:** "Open institution panel" opens `NEXT_PUBLIC_ADMIN_PANEL_URL`. "Open as owner" opens `<panel>/?impersonate=<institutionId>`.
- **Design rules:** follow `AGENTS.md`. Use only the `globals.css` tokens, and run `npm run check:tokens`.
- **Shared code:** `globals.css`, `src/components/ui/*` and the SaaS contract (`src/types/saas.ts`, `src/lib/saas*.ts`, `src/lib/planAccess.ts`, `src/validations/saasSchema.ts`) are copies of the files in `lms-admin-panel`. Change both apps when you change them.
