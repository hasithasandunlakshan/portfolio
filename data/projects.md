# Personal Projects

<!--
  HOW TO ADD / EDIT A PROJECT
  ───────────────────────────
  Copy any block below and fill in your own details.

  REQUIRED: title (## line)
  OPTIONAL: date, stack, link, repo, image, status

  image path is relative to the portfolio root, e.g.:
    image: images/projects/myproject.png

  Separate projects with a blank line + --- + blank line.
  Bold text in bullets: **bold text**
-->

## Agenda — Multi-tenant Booking & Subscription SaaS
date: Jan 2026 – Jun 2026
stack: Next.js · Supabase · Stripe · Twilio · TypeScript
link: https://agenda-online.it/
image: images/projects/agenda.png

- Built a **bitmask-based scheduling engine** representing 24-hour availability windows as binary sequences, reducing slot-conflict checks to constant time.
- Designed a Supabase/PostgreSQL schema with **Row Level Security** for data isolation between business accounts.
- Integrated **Stripe** for subscription billing with proration logic for mid-cycle plan changes, and **Twilio** for automated appointment confirmations and reminders.

---

## Edelivery.lk — Delivery Logistics Platform
date: Jan 2026 – Mar 2026
stack: NestJS · Next.js · PostgreSQL · Docker · GHCR · DigitalOcean · GitHub Actions
link: https://edelivery.lk
image: images/projects/edelivery.png

- Architected a **multi-tenant platform** serving Riders, Merchants, and Admin panels with isolated workflows per role.
- Built an **offline-capable PWA** in Next.js so riders can keep working through intermittent connectivity.
- Designed backend **microservices in NestJS** and PostgreSQL for delivery logistics with multi-tenant data isolation.
- Set up **GitHub Actions CI/CD** to build and push Docker images to GHCR for zero-downtime deploys to DigitalOcean.

---

## MSRA — Medical Exam Prep Platform
date: Apr 2025 – May 2025
stack: Next.js · MongoDB · TypeScript · Tailwind CSS
link: https://www.acemsra.com/
image: images/projects/msra.png

- Built a web application for MSRA exam preparation with user registration, quiz purchase, attempts review, and question commenting.
- Designed the database and implemented **secure authentication** and role-based authorization.

---

## HostPilot — Short-term Rental Booking SaaS
status: In progress
stack: Next.js 15 · Supabase · Stripe · TypeScript

- Multi-tenant SaaS platform that pre-builds direct booking websites for short-term rental hosts, so they can take bookings without paying OTA commission.
- Built the frontend around **Next.js 15 server components** with a multi-tenant theme and section registry pattern.
- Go-to-market designed as demo-first and sales-led rather than self-serve, to match the target customer.

---

## opensource-showcase — npm v0.1.7
date: Jan 2026 – Current
stack: Node.js (ESM) · Octokit · Inquirer.js · Chalk · Ora · Conf
repo: https://github.com/hasithasandunlakshan/opensource-showcase

- CLI tool that scans a GitHub account's merged pull requests and generates a structured `contributions.json` plus a static profile page.
- Published to npm; built on the **GitHub API via Octokit** with an interactive setup flow.

---

## Single-Vendor E-Commerce Platform
date: Jun 2024 – Nov 2024
stack: Next.js · MySQL · Tailwind CSS
repo: https://github.com/hasithasandunlakshan/DATABASE_PROJECT_SEMESTER3-SINGLE_VENDOR_ECOMMERCE-PLATFORM

- Designed and implemented a **normalised MySQL database** with triggers and stored procedures to automate events.
- Ensured ACID property preservation through transactions.

---


# Client Work

<!--
  CLIENT WORK projects follow the same format as above.
  Add image paths under images/projects/ once you have screenshots.
-->

## Shilpa Education
stack: Next.js · Tailwind CSS
link: https://shilpa.org/
image: images/projects/shilpa.png

An adaptive online learning platform designed for individual learning styles. Features personalized course guidance, flexible pacing, and clear learning paths for beginners through advanced students.

- Adaptive learning paths tailored to individual students
- Experienced educators focused on curiosity and critical thinking
- Interactive quizzes and hands-on projects for active learning

---

## Celestia — Event Management System
stack: Next.js · Stripe · PostgreSQL
link: https://celestia25.vercel.app/
image: images/projects/celestia.png

A modern event management platform with interactive seat selection and meal pre-ordering. Built for the Leo Club of University of Moratuwa candle night dinner event.

- **Interactive seat map** for visual seat selection — prevents double bookings
- Meal pre-ordering for advance food preference collection
- Comprehensive admin panel with analytics and payment approval

---
