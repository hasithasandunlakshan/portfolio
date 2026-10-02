# Personal Projects

<!--
 HOW TO ADD / EDIT A PROJECT
 ───────────────────────────
 REQUIRED: title (## line)
 OPTIONAL: role, date, stack, link, repo, image, status

 image path is relative to the portfolio root, e.g.:
   image: images/projects/myproject.png

 Separate projects with a blank line + --- + blank line.
 Bold text in bullets: **bold text**
-->

## Agenda Online — Multi-Tenant Appointment Booking Platform
role: Full-stack Engineer
date: Jan 2026 – Jun 2026
stack: Next.js · TypeScript · PostgreSQL · Supabase · GitHub Actions · Vercel · Stripe · Twilio
link: [https://www.agenda-online.it/](https://www.agenda-online.it/)
image: images/projects/agenda-online.png

- Architected a multi-tenant appointment booking platform with a **bitmask-based scheduling engine** for availability and slot-conflict checks.
- Designed the PostgreSQL/Supabase data model with **Row Level Security and RPC-based operations** for tenant isolation and transactional workflows.
- Built **GitHub Actions workflows** for pull-request preview deployments, staging and production deployments, and Supabase database migrations.
- Added PR-level migration validation by reconstructing the production database baseline locally before applying pending migrations.
- Integrated Stripe subscription billing and Twilio reminders, with scheduled background workflows using **Vercel Cron**.

---

## EDelivery.lk — Multi-Tenant Delivery Management Platform
role: Full-stack / DevOps Engineer
date: Jan 2026 – Mar 2026
stack: NestJS · Next.js · PostgreSQL/PostGIS · Docker · Docker Compose · GitHub Actions · GHCR · DigitalOcean · Terraform · Ansible · Cloudflare R2
link: [https://edelivery.lk](https://edelivery.lk)
image: images/projects/edelivery.png

- Built a tenant-aware delivery platform with workflows for riders, merchants, and administrators, together with an **offline-capable rider PWA** for unreliable network conditions.
- Set up separate **staging and production environments on DigitalOcean** using Terraform with environment-specific domain routing.
- Built GitHub Actions pipelines to publish versioned Docker images to **GHCR** and deploy them to DigitalOcean droplets over SSH.
- Used **Ansible** to configure production servers and automate nightly PostgreSQL backups to **Cloudflare R2**.
- Deployed the backend with Docker Compose behind Nginx Proxy Manager, with deployment health checks and automatic cleanup of old images.

---

## Ellaam — Delivery Management & Tracking Platform
role: Full-stack / DevOps Engineer
stack: TypeScript · Node.js · Express · Next.js · PostgreSQL · Supabase · AWS EC2 · ECR · Terraform · Docker · GitHub Actions
image: images/projects/project-placeholder.svg

- Designed the PostgreSQL/Supabase data layer with relational constraints and database-side rules for data integrity.
- Implemented backend integrations using **PostgreSQL triggers, webhooks, and Supabase Edge Functions**.
- Defined AWS infrastructure with **Terraform** for EC2, ECR, IAM roles, and security groups.
- Built a GitHub Actions pipeline to publish Docker images to ECR and deploy the backend to EC2 using **OIDC-based AWS authentication**.

---

## SriPage — On-Premises Document Processing Platform
role: Final Year Project
date: Sep 2026 – Present
status: In progress
stack: Next.js · NestJS · BullMQ · PostgreSQL · MinIO · Docker · GitHub Actions
image: images/projects/project-placeholder.svg

- Architected an **on-premises distributed system** with backend services and separate worker processes for document processing.
- Designed asynchronous processing with **BullMQ queues** so preprocessing and additional workloads can run independently across workers.
- Used PostgreSQL for application data and **MinIO for on-premises object storage**.
- Set up a **self-hosted GitHub Actions runner** inside the on-premises network because GitHub-hosted runners cannot directly access the infrastructure.
- Designed the architecture to support additional processing pipelines, including future **VLM-based workloads**.

---

## DevOps Home Lab — Linux Infrastructure & Automation
role: DevOps Home Lab
status: Ongoing
stack: Ubuntu · Terraform · Ansible · Docker · GitLab · HAProxy · Prometheus · Grafana
image: images/projects/project-placeholder.svg

- Set up multiple Ubuntu VMs with **Terraform** for backend services, load balancing, and monitoring.
- Used **Ansible** to configure servers and deploy multiple backend instances.
- Configured **HAProxy** to distribute traffic between backend instances and tested backend failure scenarios.
- Added **Prometheus and Grafana** for system and service monitoring.

---

## opensource-showcase — npm v0.1.7
role: Open-source Maintainer
date: Jan 2026 – Present
stack: Node.js (ESM) · Octokit · Inquirer.js · Chalk · Ora · Conf
repo: [https://github.com/hasithasandunlakshan/opensource-showcase](https://github.com/hasithasandunlakshan/opensource-showcase)
npm: [https://www.npmjs.com/package/opensource-showcase](https://www.npmjs.com/package/opensource-showcase)
image: images/projects/opensource-showcase.png

- Built and published an npm CLI that scans a GitHub account's merged pull requests and generates structured `contributions.json` data and a static profile page.
- Integrated the **GitHub API through Octokit** with an interactive command-line setup flow.

---

## Open Source Contributions — Supabase & AsyncAPI
role: Open-source Contributor
date: 2026 – Present
stack: TypeScript · React · Web APIs
repo: [https://hasithasandunlakshan.github.io/.opensource/](https://hasithasandunlakshan.github.io/.opensource/)
image: images/projects/project-placeholder.svg

- Contributed **32 merged pull requests** across Supabase and AsyncAPI projects.
- Fixed a memory leak and rendering issues in Supabase's WebGL globe component using `ResizeObserver` and corrected stale event-listener cleanup logic.
- Built a custom dropdown filter and an `IntersectionObserver`-based scroll-spy implementation for AsyncAPI web projects.

---

## MSRA — Medical Exam Prep Platform
role: Full-stack Engineer
date: Apr 2025 – May 2025
stack: Next.js · MongoDB · TypeScript · Tailwind CSS
link: [https://www.acemsra.com/](https://www.acemsra.com/)
image: images/projects/msra_0.png

- Built a full-stack exam preparation platform with registration, quiz purchases, attempt review, and question discussions.
- Designed the database and implemented authentication and role-based authorization.

---

## Single-Vendor E-Commerce Platform
role: Backend Engineer
date: Jun 2024 – Nov 2024
stack: Next.js · MySQL · Tailwind CSS
repo: [https://github.com/hasithasandunlakshan/DATABASE_PROJECT_SEMESTER3-SINGLE_VENDOR_ECOMMERCE-PLATFORM](https://github.com/hasithasandunlakshan/DATABASE_PROJECT_SEMESTER3-SINGLE_VENDOR_ECOMMERCE-PLATFORM)
image: images/projects/Ecommerce.png

- Designed and implemented a **normalized MySQL database** for a single-vendor e-commerce platform.
- Used triggers, stored procedures, and transactions to automate database operations while preserving ACID properties.

---

# Client Work

## HostPilot — Short-Term Rental Booking SaaS
role: Software Engineer
status: In progress
stack: Next.js 15 · Supabase · Stripe · TypeScript
image: images/projects/project-placeholder.svg

- Designed and developed a multi-tenant SaaS platform for short-term rental hosts to operate direct booking websites outside traditional OTA platforms.
- Built the frontend using **Next.js 15 Server Components**, with tenant-specific themes and a reusable section registry.
- Worked across system design, frontend, backend, database, and deployment.

---

## Shilpa Education
role: Full-stack Engineer
stack: Next.js · Tailwind CSS
link: [https://shilpa.org/](https://shilpa.org/)
image: images/projects/shilpa.png

- Developed the web application for an online learning platform using Next.js and Tailwind CSS.
- Implemented interfaces for course guidance, learning paths, quizzes, and educational content.

---

## Celestia — Event Management System
role: Full-stack Engineer
stack: Next.js · Stripe · PostgreSQL
link: [https://celestia25.vercel.app/](https://celestia25.vercel.app/)
image: images/projects/celestia.png

- Built an event management platform with an **interactive seat-selection system** designed to prevent duplicate bookings.
- Added meal pre-ordering and administrative workflows for payment approval and event management.
- Built an admin dashboard for event and booking data.