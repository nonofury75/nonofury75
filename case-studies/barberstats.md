# BarberStats — Vertical SaaS for Salon Operations

[Back to portfolio](../README.md)

## Executive summary

BarberStats is a role-based business application that turns a barbershop's daily operations into one structured workflow: team onboarding, point of sale, revenue tracking, commissions, cash control, daily closing, alerts, and performance history.

The application is designed for two very different users. Owners need visibility and control; barbers need a fast mobile workflow that does not slow down service.

## Business problem

Many independent salons still combine a payment terminal, paper notes, spreadsheets, messaging, and end-of-day manual calculations. This creates:

- unclear individual performance;
- commission-calculation errors;
- cash discrepancies;
- no durable closing history;
- slow owner reporting;
- poor operational visibility across the team.

## Product scope

### Owner experience

- Secure owner authentication and salon onboarding
- Team and access management
- Revenue dashboard with cash/card breakdown
- Barber performance and commission tracking
- Daily closing snapshots and cash reconciliation
- Alerts for discrepancies and important activity
- Transaction and closing history
- Salon preferences and operational settings

### Barber experience

- Fast shop-code, identifier, and PIN access
- Mobile-first point-of-sale workflow
- Individual transaction history
- Performance and motivation experience
- PWA installation and web push notifications

## Architecture

| Concern | Implementation |
| --- | --- |
| Application | Next.js 15, React 19, TypeScript |
| Data and authentication | Supabase SSR |
| Forms and validation | React Hook Form and Zod |
| Billing infrastructure | Stripe |
| Transactional email | Resend |
| Product analytics | PostHog |
| Notifications | Service worker and Web Push |
| Interface | Tailwind CSS, shadcn, Base UI, Framer Motion |

## Engineering highlights

- Separation of owner and employee permissions
- Server-rendered authenticated workflows
- Cash/card transaction modelling
- Configurable percentage-based commissions
- Durable daily closing snapshots
- Cash-difference detection
- PWA and iOS push-notification handling
- Mobile QA for real in-shop usage
- Shared validation schemas across business forms

## Commercial relevance

BarberStats is a reusable example of how a manual industry workflow can become a focused vertical SaaS. The same product-engineering approach applies to clinics, training centres, agencies, hospitality, recruitment, transport, field services, and other operational businesses.

## Source visibility

The product source and data architecture are private. A guided product demonstration and technical walkthrough can be provided for qualified projects.
