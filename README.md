## Joshua Ejiobih

Software engineer in Lagos, Nigeria. Frontend by trade, increasingly interested in what happens behind it.

I spent the last year and a half building client software across healthcare, UK immigration compliance and community platforms - frontend architecture, AI integration, authentication and access control, and the logging that makes production behaviour visible when something breaks.

---

**Work I'd point at**

**Sponsor Compliance System** - a compliance platform for UK Home Office Licensed Sponsors. It had been prototyped on a managed platform that offered no database access and no export path, and the data in it was real. I designed a server-side extraction endpoint restricted to Super Administrators, moved the data across in foreign key dependency order, and imported it into an environment the client owns. The platform runs on that data today.

**FoodRisk AI** - an allergen and ingredient analysis tool. Built the frontend from scratch. Replaced OCR with AI-assisted image understanding once it was clear the accuracy wasn't there, and built a key rotation system that fails over between Gemini keys on quota exhaustion so the AI features stay up.

**Spirit Connect** - a guided prayer and journaling platform, built from scratch. The hard problem wasn't the backend; it was getting an automated audio session to behave identically on an iPhone and a desktop browser.

---

**Stack**

TypeScript, JavaScript, React, Supabase, Edge Functions, Tailwind, Gemini API, Cloudflare, Vercel, Flutter, Git

---

**Elsewhere**

Portfolio: [joshua-ejiobih-portfolio.vercel.app](https://joshua-ejiobih-portfolio.vercel.app)

LinkedIn: [linkedin.com/in/joshua-ejiobih](https://www.linkedin.com/in/joshua-ejiobih/)

Email: joshuaejiobih@gmail.com

---

*Every difficult problem teaches you how the next system should be built.*
