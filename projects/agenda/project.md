# Agenda.Online.it
date: Jan 2026 – Jun 2026
stack: Next.js · Supabase · Stripe · Twilio · TypeScript

## Overview
Agenda brings booking, subscriptions, and automated appointment communication into one workspace for service businesses. The project focused on keeping scheduling fast while isolating every business account's data.

## What I built
- A bitmask-based scheduling engine representing 24-hour availability windows as binary sequences for constant-time slot conflict checks.
- A Supabase/PostgreSQL schema with Row Level Security to isolate data between business accounts.
- Stripe subscription billing with proration logic for mid-cycle plan changes.
- Twilio-powered appointment confirmations and reminders.

## Links
- Live product | https://www.agenda-online.it/