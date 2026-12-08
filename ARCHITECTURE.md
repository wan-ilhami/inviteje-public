# Architecture

High-level, public-safe view of how Inviteje is built. No internal URLs, credentials or infrastructure identifiers.

```mermaid
flowchart LR
  Host[Host browser] --> FE[Web app<br/>Next.js, server actions]
  Guest[Guest browser] --> FE
  Guest -->|camera uploads, feed| API[Photos and RSVP API<br/>Express]
  FE -->|RSVP forward, signed host token| API
  FE --> PG[(Postgres + RLS)]
  API --> PG
  FE --> RD[(Redis)]
  API --> RD
  FE --> S3[(Object storage)]
  API --> S3
  API --> GD[(Cold archive)]
```

## Two products, one platform

1. **Wedding Invitations**: invitation creation, RSVP, wishes, planning tools, billing and the admin console. A Next.js app with server-rendered pages and server-side data access.
2. **Wedding Photos**: a disposable-camera album. Guests join with a link, shoot in the phone browser and see a shared feed. Served by a dedicated Express API with its own schema.

The two share infrastructure but not a data model. The RSVP route is also available on the API service, and the web app forwards RSVPs to it when configured, with an in-process fallback.

## Multi-tenancy

Every tenant's data (invitations, guests, wishes, wallet) is isolated with Postgres Row-Level Security, enabled and forced. The runtime connects with a role that cannot bypass it, and each request runs scoped to the authenticated tenant, so a bug in application code cannot read another tenant's rows.

## Templates

Each template is visually distinct but implements the same guest-facing contract: RSVP, wishes, calendar, locale switching, password gate and gallery. An automated validator checks every template before it ships.

## Auth and trust

Hosts and admins use secure session cookies with strong password hashing and optional admin two-factor. Guests need no account: a personal link identifies them, and Photos guests hold a short-lived token bound to one album and device. The web app and API trust each other through signed tokens and shared secrets.

## Media and storage

Uploads go straight from the client to S3-compatible storage through presigned URLs, so media never passes through the application servers. After an event, media moves to a cold archive and hot storage is purged on a schedule.

## Scheduled jobs

Daily jobs roll up analytics, apply the data-retention policy and archive finished albums.

## Deployment

Frontend and backend deploy as two separate serverless projects, with managed Postgres and Redis. Database migrations run as a deploy step, never at boot.
