**Agenda Online — Multi-Tenant Appointment Booking Platform**  
*Jan 2026 – Jun 2026 | Live: agenda-online.it*

*Tools: Next.js, TypeScript, PostgreSQL, Supabase, GitHub Actions, Vercel, Stripe, Twilio*

- Architected a multi-tenant appointment booking platform with a bitmask-based scheduling engine for efficient availability and slot-conflict checks.
- Built GitHub Actions workflows for automatic pull-request preview deployments, staging and production deployments, and Supabase database migrations.
- Implemented PR-level migration validation by reconstructing the production database baseline locally and applying pending migrations before merge.
- Automated scheduled background workflows for Stripe recovery and appointment reminders using Vercel Cron.


**Ellaam — Delivery Management & Tracking Platform**  
*[Date] | [GitHub / Live]*

*Tools: TypeScript, Node.js, Express, Next.js, PostgreSQL, Supabase, AWS EC2, ECR, Terraform, Docker, GitHub Actions*

- Architected the backend and data layer for a delivery management and tracking platform.
- Implemented backend integrations using PostgreSQL triggers, webhooks, and Supabase Edge Functions.
- Defined AWS infrastructure with Terraform for EC2, ECR, IAM roles, and security groups.
- Built a GitHub Actions pipeline to publish Docker images to ECR and deploy the backend to EC2 using OIDC-based AWS authentication.


**EDelivery.lk — Multi-Tenant Delivery Management Platform**  
*[Date] | Live: edelivery.lk / [GitHub]*

*Tools: DigitalOcean, Terraform, Ansible, Docker, Docker Compose, GitHub Actions, GHCR, Nginx Proxy Manager, PostgreSQL/PostGIS, Cloudflare R2, Vercel*

- Built separate staging and production environments on DigitalOcean with Terraform-based infrastructure provisioning and domain routing.
- Built GitHub Actions CI/CD pipelines to publish versioned Docker images to GHCR and deploy them to staging and production droplets over SSH.
- Used Ansible to configure production servers and automate nightly PostgreSQL backups to Cloudflare R2.
- Deployed the backend with Docker Compose behind Nginx Proxy Manager, with automatic cleanup of old container images.
- Automated quality checks and Vercel deployments for the merchant and rider applications.

**DevOps Home Lab — Linux Infrastructure & Automation**  
*[Date] | GitLab: Private Repository*

*Tools: Ubuntu, Terraform, Ansible, Docker, GitLab, HAProxy, Prometheus, Grafana*

- Set up multiple Ubuntu VMs with Terraform for backend services, load balancing, and monitoring.
- Used Ansible to configure the servers and deploy multiple backend instances, with HAProxy distributing traffic between them.
- Added Prometheus and Grafana to monitor system and service metrics across the environment.

**SriPage — On-Premises Document Processing Platform**  
*Sep 2026 – Present | Final Year Project*

*Tools: Next.js, NestJS, BullMQ, PostgreSQL, MinIO, Docker, GitHub Actions*

- Architected an on prem distributed system with  backend services and separate worker processes for document processing.
- Designed asynchronous processing with BullMQ queues so preprocessing and other processing workloads can run independently and scale across workers.
- Set up a self hosted GitHub Actions runner inside the on premises environment to run CI/CD workflows where external runners could not directly access the infrastructure.
- Designed the platform to support additional processing pipelines, including VLM based workloads.
- Used PostgreSQL for application data and MinIO for on-premises object storage.