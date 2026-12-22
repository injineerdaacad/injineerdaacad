# Eng. Mohamed Ahmed Yusuf (Engineer Honest)

Full-stack, AI and DevOps engineer in Mogadishu, Somalia, known as Engineer Honest. Founder of [Kalsooni ICT Solutions](https://kalsooni.com).

[![Email](https://img.shields.io/badge/Email-injineerdaacad%40gmail.com-0e75b6?style=flat&logo=gmail&logoColor=white)](mailto:injineerdaacad@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-injineerdaacad-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/injineerdaacad)
[![Website](https://img.shields.io/badge/Website-injineerdaacad.dev-222222?style=flat&logo=googlechrome&logoColor=white)](https://injineerdaacad.dev)

I build business software: ERP systems, the APIs behind them, and the web and mobile apps that use them. I work in Python with Flask, and in TypeScript with the MERN stack, Next.js and React Native. Most of my work is on the back end: accounting, HR, reports, REST APIs, payments and security.

## Kalsooni

**Kalsooni ICT Solutions** · Founder · Nov 2026 – present · Self-employed · Hybrid · Taleh, Hodan, Mogadishu

I founded Kalsooni ICT Solutions to build **Kalsooni**, an ERP sold as a subscription to businesses in Somalia. It starts with accounting, stock, selling and buying, then adds point of sale, HR and payroll, and fixed assets. It records cash, bank and mobile money payments, each with its transaction ID, works in USD, SOS and SLSH, and in English and Somali.

- I designed the architecture and recorded more than 280 design decisions.
- I made a full brand kit and drafted the legal documents: terms of service, privacy policy, SLA, data processing agreement and contracts.
- Stack: Next.js, TypeScript, PostgreSQL with one database per customer, Prisma, Better Auth, Redis, BullMQ, Bun, and Docker Compose behind Nginx on Contabo.
- I first wrote the server setup as code with OpenTofu, cloud-init and Ansible, then moved to one Docker Compose setup, which a small team can run more easily.
- I'm building the first release now: the ERP, the Console we run the business from, and the websites. An Expo mobile app comes later.

## Experience

**Bulaal Consultancy** · Full-Stack, AI & DevOps Engineer · Nov 2026 – present · Full-time · Hybrid · Mogadishu

Bulaal Consultancy is a software consultancy in Mogadishu. I develop and maintain its ERP systems, and look after deployment and the servers.

- I built an MCP server that lets AI assistants such as Claude and ChatGPT work with the ERP securely, with OAuth sign-in and role-based access.

**Taskplete (InfinitiERP)** · Full-Stack & DevOps Developer · May 2025 – Oct 2026 · Intern May – Oct 2025, then full-time · Hybrid · Mogadishu

I worked on InfinitiERP, a Flask and PostgreSQL ERP used by airlines, travel agencies, education institutions and other businesses. I joined as an intern in May 2025 and worked full-time from November 2025 until October 2026. I made more than 1,800 commits across 14 of its repositories.

- **AMS (airline), 277 commits:** I was the main developer. Flight schedules, fares, bookings, ticket printing, refunds and flight manifests, and a versioned REST API with Swagger docs for the mobile booking app.
- **TAMS (travel agency), 207 commits:** I was the main developer. Ticketing, visa processing, flight manifests, cargo with WhatsApp updates in Somali, and sales and purchase invoices.
- **EDU (education), 647 commits:** I built most of it. The public admission portal, fees and receipts, result uploads, transcripts, numbered certificates and clearance cards.
- **Shared core, 534 commits:** cost centres, VAT, payment approvals, bank transaction import with duplicate checks, write-off reports, employee records, attendance reports, onboarding and termination forms, the WaafiPay payment gateway, and English and Somali translations.
- **Security:** 2FA/OTP, forced password changes, rate limiting, reCAPTCHA, sign-in audit logs and IP blocking, and a fix for an open-redirect vulnerability.
- **Backups and deployment:** server-to-server and cloud-drive backups, and deployment scripts for client sites.

**Somali National University (SNU), ICT Software Section** · Software Development Intern · Feb 2026 – Aug 2026 · Internship · Hybrid · Mogadishu

I worked under supervision on the university's education system (Flask and PostgreSQL), with more than 100 commits. My main work was the result-approval workflow, so each faculty can approve and publish only its own students' results. I also tested changes, documented the modules I worked on, and helped with routine Linux and Contabo deployment checks.

## Projects

**[Online Voting System](https://github.com/injineerdaacad/online-voting-system)** · SNU election platform

An election platform for Somali National University (SNU), with an admin dashboard, a student mobile app and one API behind both.

- The database itself makes sure each student votes only once in an election.
- Results update live over Socket.IO.
- The student app's AI election assistant answers from prepared and election-specific answers first, then asks Gemini, with caching and a daily limit.
- It has three user roles, each with its own access, and runs on Vercel behind Cloudflare.

Stack: Node.js, Express, MongoDB, Socket.IO, JWT, React, TypeScript, Expo, Gemini

[Admin dashboard](https://ovs.injineerdaacad.dev) · [Student app (web)](https://vote.injineerdaacad.dev)

**[SITS](https://github.com/injineerdaacad/sits)** · Somali Intercity Transport System

A bus booking platform for routes, passengers and cargo, with three role-based dashboards. It runs on Vercel.

- It manages cities, stations, routes and vehicles in one place.
- Passenger bookings, cargo bookings and payments share one system.
- Supabase Row Level Security enforces each role's access in the database.

Stack: React, Vite, React Router, Tailwind CSS, Supabase

[Live site](https://sits.injineerdaacad.dev)

**[Livestock Doctor](https://github.com/injineerdaacad/livestock-doctor)** · AI chatbot for farmers

A RAG chatbot that gives farmers livestock health advice in Somali or English. A Dugsiiye AI engineering exercise.

- It answers from a knowledge base of 22 camel, goat, sheep and cattle diseases, not from the model alone.
- Gemini embeddings and cosine similarity find the closest disease.
- It takes photos, and points urgent cases to the nearest vet.

Stack: Next.js, TypeScript, Vercel AI SDK, Gemini, RAG

**[Price Agent](https://github.com/injineerdaacad/price-agent)** · Price comparison agent

A price comparison agent that finds real sellers and their prices. A Dugsiiye AI engineering exercise.

- A multi-agent pipeline works in six stages: understand, search, verify, match, normalise and rank.
- It checks each result against a real web page before showing it, so it doesn't make up sellers or prices.

Stack: Next.js, TypeScript, Inngest AgentKit, Gemini, Serper

## Education

**Somali National University (SNU)** · BSc in Computer Science · Sep 2021 – Feb 2026 · Mogadishu

I graduated in February 2026, then interned in the university's ICT Software Section.

**Dugsiiye** · Full-Stack and AI Engineering programme · Mar 2025 – Feb 2027 · Online · Two-year programme

I've completed all the courses and mentor-reviewed exercises; the certificate is pending. It covered HTML, CSS, Tailwind, JavaScript, TypeScript, React, SQL and MongoDB, Node.js and Express, MERN, Next.js, React Native, Docker and VPS deployment, SaaS engineering, and AI engineering (LLM apps, RAG, multi-agent systems and agentic coding with Claude Code).

**Al-Imra Primary & Secondary School** · Primary and secondary school · Aug 2013 – Jun 2021 · Taleh, Hodan, Mogadishu

I studied here for eight years. In 2020–2021, my last year, I was named the best class monitor.

## Awards and certificates

- Dugsiiye scholarship, one of six winners, Mar 2025
- Internship completion certificate, Full-Stack Developer intern, May – Oct 2025, Taskplete, Oct 2025
- Internship experience letter, Software Development Intern, ICT Software Section, Feb – Aug 2026, signed by the HR director, Somali National University (SNU), Nov 2026
- Certificate of honour, best class monitor of 2020–2021, Al-Imra Primary & Secondary School, May 2021

## Skills

- **Programming languages:** Python, JavaScript, TypeScript, SQL, Bash
- **Back end:** Flask, SQLAlchemy, Celery, Jinja2, WTForms, Node.js, Express, Socket.IO, REST APIs with Swagger
- **Front end:** HTML and CSS, Tailwind CSS, Bootstrap, React, Next.js, React Hook Form, Zod, Zustand
- **Mobile:** React Native (Expo)
- **Databases:** PostgreSQL, MongoDB, Redis, Supabase
- **AI:** LLM APIs (OpenAI, Gemini, Claude), prompt engineering, tool calling, RAG, AI agents and multi-agent systems (Inngest AgentKit), Vercel AI SDK, MCP, Claude Code
- **DevOps:** Linux, Git and GitHub, Docker, Nginx, OpenTofu, cloud-init, Ansible, Contabo, Vercel, Railway
- **Security:** JWT, RBAC, 2FA/OTP, rate limiting, reCAPTCHA, audit logs, IP blocking
- **Integrations:** WaafiPay, WhatsApp, SMS, email, Cloudinary
- **Spoken languages:** Somali (native), English

## Contact

- Website email: info@injineerdaacad.dev
- Email: injineerdaacad@gmail.com
- Kalsooni: [kalsooni.com](https://kalsooni.com), info@kalsooni.com
- Website: [injineerdaacad.dev](https://injineerdaacad.dev)
- LinkedIn: [linkedin.com/in/injineerdaacad](https://www.linkedin.com/in/injineerdaacad)
- GitHub: [github.com/injineerdaacad](https://github.com/injineerdaacad)
- X: [@injineerdaacad](https://x.com/injineerdaacad)

I'm open to remote or on-site work on ERP systems, SaaS products, and full-stack or AI applications.
