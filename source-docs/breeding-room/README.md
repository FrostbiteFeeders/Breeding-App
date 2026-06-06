# Breeding Room Summary Daily Log

**File:** `index.html`
**Storage key:** `breedingRoom_v2`

---

## Structure

| Component | Value |
|---|---|
| Racks | 6 |
| Bins per rack | 60 |
| Total bins | 360 |
| Bin ID format | `R{rack}B{bin}` — e.g. `R1B1`, `R3B45` |

### Rack Colors
| Rack | Color |
|---|---|
| Rack 1 | Green `#4ade80` |
| Rack 2 | Blue `#60a5fa` |
| Rack 3 | Orange `#fb923c` |
| Rack 4 | Purple `#c084fc` |
| Rack 5 | Yellow `#fbbf24` |
| Rack 6 | Red `#f87171` |

---

## Tracked Fields Per Bin

| Field | Description |
|---|---|
| `males` | Current male count |
| `females` | Current female count |
| `pulledFemales` | Cumulative females removed |
| `pinkies` | Cumulative pinkies found |
| `deaths` | Cumulative deaths |
| `species` | Optional label (strain, notes) |
| `lastUpdated` | Timestamp of last event |
| `log[]` | Full event history array |

---

## Log Event Types

| Type | Action | Effect |
|---|---|---|
| `add` | Add Animals | Increments males and/or females |
| `death` | Record Deaths | Decrements live count, increments deaths |
| `pull` | Pull Females | Decrements females, increments pulledFemales |
| `pinkies` | Log Pinkies | Increments pinkies count |

---

## localStorage Data Shape

```json
{
  "bins": {
    "R1B1": {
      "id": "R1B1",
      "rack": 1,
      "binNum": 1,
      "species": "Fancy Rats",
      "males": 2,
      "females": 5,
      "pulledFemales": 1,
      "pinkies": 8,
      "deaths": 0,
      "lastUpdated": "Jun 3, 10:30 AM",
      "log": [
        {
          "type": "add",
          "action": "+2M, +5F",
          "note": "Initial setup",
          "time": "Jun 3, 10:30 AM"
        }
      ]
    }
  }
}
```

---

## Key JavaScript Functions

| Function | Purpose |
|---|---|
| `initBins()` | Creates all 360 bin objects if missing |
| `renderSummary()` | Updates room-wide totals bar |
| `renderTabs()` | Builds rack tab buttons |
| `renderRackView()` | Renders all 60 bin cards for active rack |
| `showBinDetail(id)` | Opens single bin detail view |
| `openLogModal(type)` | Opens counter modal for logging |
| `submitLog()` | Saves log entry, updates counts |
| `showPrint()` | Renders printable label with QR |
| `exportCSV()` | Downloads all bin data as CSV |

---

## QR Code Behavior

Each bin's QR encodes:
```
{current_page_url}#{binId}
```
e.g. `https://yourhost.com/breeding-room/#R1B1`

On scan, `checkHash()` reads the URL hash and routes directly to that bin's detail view.

---

## Modifying Rack / Bin Count

To change the number of racks or bins, update these two constants at the top of the `<script>` block:

```js
const NUM_RACKS = 6;       // change to desired rack count
const BINS_PER_RACK = 60;  // change to desired bins per rack
```

Also update `RACK_COLORS` array to match the number of racks (one hex color per rack).
