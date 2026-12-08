# Inviteje

**Shareable wedding and event invitations with live RSVP, guest wishes, a guest photo camera and a full planning dashboard.**

Inviteje is a multi-tenant web app for couples and the wedding planners who run weddings for them. Pick one of 52 hand-built templates, send each guest a personal link, collect RSVPs and wishes, plan seating and check-in, and let guests shoot photos on a shared "disposable camera" album, all from the phone browser with nothing to install.

Who it is for: couples planning a wedding or other celebration, planners and venues managing several clients, and the guests who receive the link.

## Screenshots

| | |
|---|---|
| ![Landing page](./assets/screenshots/landing.png) | ![Template catalogue](./assets/screenshots/template-catalog.png) |
| ![Invitation opener](./assets/screenshots/invitation-opener.png) | ![Host dashboard template picker](./assets/screenshots/dashboard-template-picker.png) |
| ![Pricing](./assets/screenshots/pricing.png) | |
| ![Burgundy Velvet](./assets/screenshots/burgundy-velvet.png) | ![Billet Doux](./assets/screenshots/billet-doux.png) |

All screenshots use demo data. Each template has its own physical archetype (wax seal, envelope, gate, paper), ambient lighting and motion.

## Features

### Templates and design
- 52 hand-built templates across 8 occasions: wedding, akad nikah, aqiqah, date, honeymoon, engagement, anniversary and party.
- 20 style categories (luxury, botanical, cultural, minimalist, editorial, heritage and more), searchable and filterable by occasion and style.
- Animated openers (wax seal, envelope, gate videos) and per-template atmosphere, background music and password gate.
- Live preview with your own names and date, a quick-preview modal and similar-design suggestions.
- Every template implements the same guest-facing contract, enforced by an automated validator.
- Template marketplace for designers, with submissions reviewed by an admin.

### Invitation editor
- Section-based builder (hero, story, schedule, venue, gallery, gifts, contacts, family and more) with a live phone, tablet and full-width preview.
- Photo upload with automatic resizing, optional passcode gate and a custom short link.
- Unsaved-changes guard, JSON import, QR code and story-card export.
- AI writing assist using providers the admin configures.
- Event types and locale switching between English, Bahasa Melayu and Simplified Chinese.

### Guests and RSVP
- Personal guest links, so each guest opens an invitation addressed to them, with a thank-you page.
- RSVP with headcount, deadline and sortable response table; wishes wall with moderation and a live wishes display.
- Guest list import from a file, groups and per-group events, reminder queue and WhatsApp invite text.
- Exports: guests, RSVPs, wishes, caterer headcount and DJ playlist (CSV).
- Add to calendar (`.ics`), countdown, maps and Waze links, prayer times.

### Event day and planning
- Banquet seating planner and table assignment.
- Usher check-in with a scanning view.
- Signage studio and printable cards.
- Hantaran and doorgift planner, wedding checklist and gift ledger with wishlist.
- Wedding projects that group invitations, plus a calendar of event dates.
- Analytics rollup per invitation.

### After the event
- Wishes book, post-event thank-you and a retention policy that erases data after a set period.
- Host-side account data export.

### Wedding Photos (guest camera)
- Guests join an album by link or QR and shoot photos and short videos in the browser camera.
- Shared live feed, per-device limits, direct-to-storage uploads and host reveal control.
- Host gallery with download and a full-resolution export manifest.
- Albums move to a cold archive after the event; hot storage is purged on a schedule.

### Teams, billing and growth
- Personal hosts and multi-client workspaces with owner, admin, planner and client-host roles plus custom roles.
- Co-hosts on an invitation and an approval step for client sign-off.
- One-time RM 100 Celebration Pass per invitation, paid from a prepaid wallet.
- Wallet top-ups by DuitNow QR or bank transfer with receipt checking and admin review.
- Referral credit for couples who bring another couple.
- Google sign-in, email verification, password reset and Cloudflare Turnstile abuse protection.

### Admin console
- Users, organizations, roles and permissions, invitations, wishes and payments.
- Template, plugin and marketplace management, AI provider settings, audit log and signup-abuse view.
- Database browser with export, health view and optional two-factor sign-in.

## Tech stack

- **Frontend:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Motion.
- **Backend:** Express 5 on Node, one service for the Photos API and the RSVP route.
- **Data:** Postgres with Row-Level Security (Drizzle ORM), Redis for rate limiting, S3-compatible object storage.
- **Services:** Cloudflare Turnstile, Google Drive (photo archive), transactional email, Telegram notifications.
- **Hosting:** Vercel (frontend and backend as separate projects), managed Postgres and Redis.

## How it is built

Two products share one repository and infrastructure but not a data model: Wedding Invitations and Wedding Photos. Tenant isolation is enforced by the database through Row-Level Security rather than by application filters. Templates are validated against one contract before they ship. See [`ARCHITECTURE.md`](./ARCHITECTURE.md) and [`VERSIONS.md`](./VERSIONS.md).

## What this repository is

The public half of Inviteje: product overview, architecture, release notes and screenshots. The application code lives in a private repository. No keys, tokens, credentials, internal URLs or customer data are published here.
