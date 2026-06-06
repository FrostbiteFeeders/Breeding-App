# Frostbite Inventory Tracker

Working file created: 2026-06-03

## Purpose

Build an internal Frostbite Feeders breeding and feeder inventory tracker with visual barcode/QR access and full room, rack, and bin tracking. The goal is constant operational visibility into feeder supply, grow-out status, maternity production, pulls, deaths, and bin-level history.

## Source Material Imported

The passed-over Claude build package has been copied into this folder unchanged:

```text
source-docs/
├── README.md
├── breeding-room/
│   ├── index.html
│   └── README.md
├── maternity-room/
│   ├── index.html
│   └── README.md
└── shared/
    ├── CODEX_PROMPTS.md
    ├── DEPLOYMENT.md
    └── QR_LABEL_GUIDE.md
```

Additional facility production context has been captured here:

```text
docs/FACILITY_MODEL_NOTES.md
source-docs/facility-production-claude-chat.txt
```

## What The Prototype Already Does

The source package contains two single-file browser apps.

Breeding room:
- 6 racks x 60 bins = 360 bins.
- Bin IDs use `R{rack}B{bin}`, for example `R1B1`.
- Tracks males, females, pulled females, pinkies, deaths, species/strain, last update, and event log.
- Generates QR codes that deep-link directly to bin details.
- Exports CSV.
- Stores data in browser `localStorage` under `breedingRoom_v2`.

Maternity room:
- 10S: 3 racks x 30 bins = 90 bins.
- 55S: 5 racks x 18 bins = 90 bins.
- 50S: 3 racks x 32 bins = 96 bins.
- Total: 260 bins.
- Bin IDs use `MR{rack}/{type}/B{bin}`, for example `MR1/10S/B1`.
- Tracks babies pulled for all bins, plus females for 50S.
- Generates QR codes that deep-link directly to bin details.
- Exports CSV.
- Stores data in browser `localStorage` under `maternityRoom_v1`.

## Main Production Gap

The prototype is useful as a UI reference, but it is not a production inventory system yet because each browser has its own isolated `localStorage`. For constant internal eyes across phones, tablets, office machines, and wall displays, the app needs a backend database and a shared event ledger.

## Existing Frostbite Infrastructure Found Locally

There is already a Frostbite tenant at:

```text
existing Frostbite VPS tenant
```

Current stack:
- Public app URL: `https://app.frostbitefeeders.com`
- Frontend: React/Vite PWA served by Nginx.
- API: Node/Express on the existing local API port.
- Database: Supabase project `ckqibrbjjmjbgvgirktf`.
- Existing purpose: document capture, extraction, review, and QuickBooks exports.
- Existing tables are document-focused and should not be mixed with inventory tables.

## Recommendation

Use the existing Frostbite PWA/API deployment pattern, but create a separate inventory module and database tables.

Recommended path:
- Keep the current document-capture app intact.
- Add inventory routes/pages under the same PWA, for example `/inventory`, `/inventory/rooms/:roomId`, `/inventory/bins/:binId`.
- Add API routes under `/api/inventory`.
- Add separate tables for rooms, racks, bins, inventory events, labels, and optionally audits.
- Reuse the existing Nginx, systemd, TLS, PWA install flow, tenant header, and deployment muscle.

SQLite is still viable if we want the inventory app fully owned by the VPS and not dependent on Supabase. But because the live Frostbite app already uses Supabase and the inventory needs multiple devices seeing the same data, Supabase/Postgres is the cleaner first move unless there is a specific reason to avoid it.

## Proposed Data Model

Minimum production schema:

```sql
rooms (
  id uuid primary key,
  tenant_id text not null default 'frostbite',
  code text not null unique,
  name text not null,
  room_type text not null,
  created_at timestamptz not null default now()
)

racks (
  id uuid primary key,
  room_id uuid not null references rooms(id),
  rack_code text not null,
  rack_number integer not null,
  bin_type text,
  color text,
  sort_order integer not null default 0
)

bins (
  id uuid primary key,
  room_id uuid not null references rooms(id),
  rack_id uuid not null references racks(id),
  bin_code text not null unique,
  bin_number integer not null,
  bin_type text,
  species text,
  notes text,
  males integer not null default 0,
  females integer not null default 0,
  pulled_females integer not null default 0,
  pinkies integer not null default 0,
  babies integer not null default 0,
  deaths integer not null default 0,
  status text not null default 'active',
  last_updated_at timestamptz,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
)

inventory_events (
  id uuid primary key,
  bin_id uuid not null references bins(id),
  event_type text not null,
  delta jsonb not null default '{}'::jsonb,
  note text,
  actor text,
  created_at timestamptz not null default now()
)

label_print_jobs (
  id uuid primary key,
  tenant_id text not null default 'frostbite',
  room_id uuid references rooms(id),
  rack_id uuid references racks(id),
  bin_id uuid references bins(id),
  label_type text not null,
  printed_at timestamptz,
  created_at timestamptz not null default now()
)
```

## Initial Seed Targets

Breeding room seed:
- Room code: `breeding`
- 6 racks.
- 60 bins per rack.
- Bin codes: `R1B1` through `R6B60`.

Maternity room seed:
- Room code: `maternity`
- 11 racks.
- 10S racks: MR1-MR3, 30 bins each.
- 55S racks: MR4-MR8, 18 bins each.
- 50S racks: MR9-MR11, 32 bins each.
- Bin codes: preserve `MR1/10S/B1` style or normalize to a URL-safe display code plus stable UUID.

## App Shape

Core views:
- Dashboard: room totals, active bins, recent events, low-stock or production alerts.
- Room view: room tabs for breeding and maternity.
- Rack view: dense visual grid of bins with color/status cues.
- Bin detail: counts, notes, QR/barcode, history, quick log actions.
- Production flow view: breeding, nursery, vacation, grow-out, and colony-management states.
- Daily work list: mothers to move, litters to cull, batches to move into grow-out, and bins needing attention.
- Scan entry: camera scan resolves QR/barcode to bin detail.
- Print labels: single bin, rack batch, room batch.
- Export: CSV by date range, room, rack, or event type.

Core actions:
- Add animals.
- Record deaths.
- Pull females.
- Log pinkies.
- Log babies pulled.
- Reset daily/period counters where needed.
- Edit notes/species/strain.
- Print or reprint labels.
- Assign a litter to a SKU target.
- Move a mother from breeding to nursery.
- Move a mother from nursery to vacation.
- Move post-wean babies into grow-out.
- Record colony-management pulls for Large/Jumbo supply.

## Barcode/QR Strategy

Use QR first because the prototype already does it and QR is more tolerant on phones in low-light facility conditions.

QR payload should be a stable HTTPS URL:

```text
https://app.frostbitefeeders.com/inventory/bins/{bin_code_or_uuid}
```

For physical labels, include:
- Human-readable bin code.
- QR code.
- Room/rack/bin info.
- Optional current counts if printing on demand.

## Implementation Plan

Phase 1:
- Add inventory schema migration.
- Add seed script for the existing breeding and maternity layouts.
- Add API endpoints for rooms, racks, bins, and events.
- Build React inventory dashboard and rack/bin views.
- Port the useful interaction patterns from the single-file prototypes.

Phase 2:
- Add QR generation and scan/deep-link support.
- Add single-label and batch-label print views.
- Add CSV export.
- Add basic staff authentication/authorization if desired.

Phase 3:
- Add offline queue for bin events.
- Add alerting/reporting: production counts, stale bins, deaths, pull totals, supply projection.
- Add audit tools and admin layout editor for changing racks/bins without code edits.

## Open Decisions

- Use existing Supabase/Postgres, or create VPS-local SQLite behind the Node API.
- Use the existing Frostbite app URL with an `/inventory` path, or create a separate subdomain such as `inventory.frostbitefeeders.com`.
- Decide whether bin codes are permanent physical IDs or whether rack/bin location can change while a UUID follows the actual container.
- Decide which staff roles can edit inventory versus read-only wall/tablet views.

## My Current Take

Start from the existing Frostbite tenant rather than from the standalone HTML files. The HTML files are valuable as UX and domain references, but production should be a synced PWA backed by the existing API/database pattern.

The safest build path is to create the inventory module beside the current document-capture module, with separate database tables and route namespaces. That gives Frostbite one installed PWA, one TLS/deploy path, and no accidental coupling between accounting documents and animal inventory.
