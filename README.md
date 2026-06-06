# Frostbite Breeding App

Internal Frostbite Feeders prototype for breeding, nursery, vacation, and grow-out inventory tracking.

## Current Status

This is a browser-based PWA prototype. It stores demo/test data in browser `localStorage` so the floor workflow can be tested before wiring the app to a shared backend.

Current build marker in `app/index.html`:

```text
sprint17-export-feedback-20260604
```

## Run Locally

From this repo:

```bash
cd app
python3 -m http.server 55658
```

Open:

```text
http://localhost:55658/
```

You can also serve `app/` with any static web server.

## App Scope

- Today screen for due culls, moves, nursery pressure, grow-out usage, and shift tally.
- Room/rack/bin tracking for breeding, nursery, and grow-out.
- Mark pregnant workflow with pregnant female count and move-to-nursery scheduling.
- Nursery cull workflow with cull count, vacation destination, staff initials, history, and tally updates.
- Start nursery and start grow-out workflows for open bins.
- Grow-out cull workflow.
- Scan / Find Bin drawer.
- CSV export with visible feedback and operational columns.

## Important Prototype Limitations

- Data is local to each browser/device.
- Multiple staff devices do not sync yet.
- This repo does not include production authentication or a shared database.
- Backend work should begin after Zach/floor workflow testing confirms the screens and actions are right.

## Recommended Next Phase

Move the local data model into the Frostbite web stack with real tables for:

- rooms
- racks
- bins
- litters/cohorts
- vacations
- SKU targets
- events/history
- staff actions

The PWA approach should remain browser-based so Chrome/agent QA can inspect it while iPhone users can install it to the home screen for floor use.
