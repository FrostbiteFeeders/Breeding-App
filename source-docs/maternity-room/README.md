# Maternity Room Summary Daily Log

**File:** `index.html`
**Storage key:** `maternityRoom_v1`

---

## Structure

| Bin Type | Racks | Bins/Rack | Total Bins | Tracks |
|---|---|---|---|---|
| 10S (Small) | 3 | 30 | 90 | Babies Pulled |
| 55S (Medium) | 5 | 18 | 90 | Babies Pulled |
| 50S (Large) | 3 | 32 | 96 | Females + Babies Pulled |
| **Total** | **11** | — | **260** | — |

### Bin ID Format
```
MR{rackNumber}/{binType}/B{binNumber}
```
Examples:
- `MR1/10S/B1` — Maternity Rack 1, 10S bin type, Bin 1
- `MR4/55S/B18` — Maternity Rack 4, 55S bin type, Bin 18
- `MR9/50S/B32` — Maternity Rack 9, 50S bin type, Bin 32

### Rack Number Assignments
| Bin Type | Rack Numbers |
|---|---|
| 10S | MR1, MR2, MR3 |
| 55S | MR4, MR5, MR6, MR7, MR8 |
| 50S | MR9, MR10, MR11 |

### Type Colors
| Type | Color |
|---|---|
| 10S | Pink `#f472b6` |
| 55S | Violet `#a78bfa` |
| 50S | Emerald `#34d399` |

---

## Tracked Fields Per Bin

| Field | Types | Description |
|---|---|---|
| `females` | 50S only | Current female count in bin |
| `babies` | All types | Cumulative babies pulled |
| `notes` | All types | Optional label / strain / DOB notes |
| `lastUpdated` | All types | Timestamp of last log entry |
| `log[]` | All types | Full event history array |

---

## Log Event Types

| Type | Available On | Action | Effect |
|---|---|---|---|
| `females` | 50S only | Add or remove females | Adjusts `females` count up or down |
| `babies` | All | Log babies pulled | Increments `babies` count |
| `reset_babies` | All | Reset baby count | Sets `babies` to 0, logs the reset |

---

## RACK_CONFIG Array

The entire rack/bin structure is driven by this config array at the top of the script:

```js
const RACK_CONFIG = [
  // 10S racks
  { rackNum: 1, type: '10S', bins: 30 },
  { rackNum: 2, type: '10S', bins: 30 },
  { rackNum: 3, type: '10S', bins: 30 },
  // 55S racks
  { rackNum: 4, type: '55S', bins: 18 },
  { rackNum: 5, type: '55S', bins: 18 },
  { rackNum: 6, type: '55S', bins: 18 },
  { rackNum: 7, type: '55S', bins: 18 },
  { rackNum: 8, type: '55S', bins: 18 },
  // 50S racks
  { rackNum: 9,  type: '50S', bins: 32 },
  { rackNum: 10, type: '50S', bins: 32 },
  { rackNum: 11, type: '50S', bins: 32 },
];
```

To add a rack, append a new object. To change bin counts, update the `bins` value.

---

## TYPE_META Object

Controls display name, color, and which fields are tracked per type:

```js
const TYPE_META = {
  '10S': { color:'#f472b6', label:'10S — Small Bins',  desc:'3 Racks · 30 Bins Each · 90 Total', tracks:['babies'] },
  '55S': { color:'#a78bfa', label:'55S — Medium Bins', desc:'5 Racks · 18 Bins Each · 90 Total', tracks:['babies'] },
  '50S': { color:'#34d399', label:'50S — Large Bins',  desc:'3 Racks · 32 Bins Each · 96 Total', tracks:['females','babies'] },
};
```

To add a new bin type, add an entry here and add matching entries in `RACK_CONFIG`.
To add female tracking to 10S or 55S, add `'females'` to their `tracks` array.

---

## localStorage Data Shape

```json
{
  "bins": {
    "MR1/10S/B1": {
      "id": "MR1/10S/B1",
      "rackNum": 1,
      "type": "10S",
      "binNum": 1,
      "notes": "Pregnant — DOB Jun 1",
      "females": 0,
      "babies": 12,
      "lastUpdated": "Jun 3, 9:15 AM",
      "log": [
        {
          "type": "babies",
          "action": "12 babies pulled",
          "note": null,
          "time": "Jun 3, 9:15 AM"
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
| `initBins()` | Creates all 260 bin objects from RACK_CONFIG |
| `renderSummary()` | Updates room-wide totals bar |
| `renderTypeTabs()` | Builds 10S / 55S / 50S tab buttons |
| `renderTypeView()` | Renders type header + rack sub-tabs |
| `renderRackBins()` | Renders bin cards for active rack |
| `showBinDetail(id)` | Opens single bin detail view |
| `openLogModal(type)` | Opens event logging modal |
| `submitLog()` | Saves entry and updates counts |
| `showPrint()` | Renders printable label with QR |
| `exportCSV()` | Downloads all 260 bins as CSV |

---

## QR Code Behavior

Each bin's QR encodes:
```
{current_page_url}#{encodedBinId}
```
e.g. `https://yourhost.com/maternity-room/#MR1%2F10S%2FB1`

The `checkHash()` function decodes the URI component on load and routes to the correct bin.
Note: Bin IDs contain `/` which are URI-encoded as `%2F` in the hash.
