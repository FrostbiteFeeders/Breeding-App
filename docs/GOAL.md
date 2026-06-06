# Frostbite Inventory Tracker Goal

## Product Goal

Build an iPhone-first floor app that tells Frostbite staff what needs to happen today across breeding, nursery, vacation, and grow-out. It must be fast enough for one-handed use with gloves and clear enough that staff do not need to understand the data model.

## MVP Acceptance

- Today screen clearly shows due culls, due moves, nursery pressure, grow-out usage, and today's tally.
- Breeding bin drawers show breeder fields only: males, females, pregnant females, note, and relevant breeder actions.
- Nursery bin drawers show SKU, cull day, litter count, mother count, Day X/Y, due date, and cull workflow.
- Grow-out bin drawers show SKU, source nursery bin, birth date, grow-out start date, Day X/Y, due date, and batch cull workflow.
- Nursery cull workflow completes without freezing, logs cull, creates vacation record, frees one nursery mother slot, updates Today.
- Mark Pregnant completes without freezing, records pregnant female count, blocks colony cull, and schedules move-to-nursery.
- Grow-out cull completes without freezing and clears stale batch metadata.
- Export CSV starts without freezing and gives visible feedback.
- Settings save validates numbers and gives visible Saved feedback.
- No row or card should look clickable unless it performs an action.
- No production workflow should rely on browser prompt/alert for primary floor tasks once the backend phase starts.

## Backend Readiness Gate

Do not move to Supabase/API until the local prototype passes a full-system QA run for Today, Rooms, Breeding drawer, Nursery drawer, Grow-out drawer, Flow, Settings, and 390px mobile usability.
