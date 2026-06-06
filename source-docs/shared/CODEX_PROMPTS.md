# Codex Prompts — Future Modifications

Ready-to-use prompts for common modifications using GitHub Copilot, Codex, or Claude.
Always specify which file you're modifying: `breeding-room/index.html` or `maternity-room/index.html`.

---

## Adding a New Rack

**Breeding Room — add a 7th rack:**
```
In breeding-room/index.html, change NUM_RACKS from 6 to 7 and add '#a78bfa' as the 7th color in RACK_COLORS.
```

**Maternity Room — add a 4th 50S rack:**
```
In maternity-room/index.html, add { rackNum: 12, type: '50S', bins: 32 } to RACK_CONFIG.
Update the TYPE_META '50S' desc string to reflect 4 Racks and 128 Total.
```

---

## Adding a New Tracked Field

**Add a "weight" field to breeding room bins:**
```
In breeding-room/index.html:
1. Add weight: 0 to the bin object in initBins()
2. Add a 'weight' log type to LOG_CONFIGS with a number input field
3. Add a Weight stat card to the detail stats row
4. Include weight in the CSV export row
```

**Add a "litter number" counter to maternity bins:**
```
In maternity-room/index.html:
1. Add litterCount: 0 to each bin in initBins()
2. In the 'babies' log modal, add a counter for 'litterNumber'
3. Display litter count on the bin card and detail view
```

---

## Adding a New Bin Type to Maternity Room

**Add a new '20S' bin type with 2 racks of 25 bins:**
```
In maternity-room/index.html:
1. Add to TYPE_META: '20S': { color:'#22d3ee', label:'20S — Extra Small', desc:'2 Racks · 25 Bins Each · 50 Total', tracks:['babies'] }
2. Add to RACK_CONFIG: { rackNum:12, type:'20S', bins:25 }, { rackNum:13, type:'20S', bins:25 }
3. Add '20S' to TYPE_ORDER array
```

---

## Switching from localStorage to a Backend

**Migrate to Supabase:**
```
In breeding-room/index.html, replace all localStorage.getItem('breedingRoom_v2') and localStorage.setItem calls
with async Supabase calls to a 'bins' table. The Supabase URL is [YOUR_URL] and anon key is [YOUR_KEY].
The bins table schema matches this object: { id, rack, binNum, species, males, females, pulledFemales, pinkies, deaths, lastUpdated, log }
where log is stored as JSONB. Make save() async and await it before UI updates.
```

---

## Adding Date Filtering to the Log

**Show only logs from today:**
```
In the renderLog() function in breeding-room/index.html, add a date filter UI above the log list.
Add buttons: "Today", "This Week", "All Time".
Filter the bin.log array by comparing entry.time against the selected range before rendering.
```

---

## Exporting to Google Sheets

**Auto-export CSV to Google Sheets on button click:**
```
In breeding-room/index.html, replace the exportCSV() function with one that POSTs the CSV data
to a Google Apps Script Web App URL (provided as a constant at the top of the script).
The Apps Script should append rows to a sheet named 'Daily Log' with today's date as the first column.
```

---

## Adding a Password / PIN Lock

**Add a simple PIN screen on load:**
```
In breeding-room/index.html, add a PIN entry view that shows before the dashboard.
The correct PIN is stored as a constant: const ACCESS_PIN = '1234'.
On correct entry, store a session flag in sessionStorage so it doesn't re-ask on page refresh within the same session.
```

---

## Mobile PWA (Installable App)

**Convert to installable PWA:**
```
In breeding-room/index.html:
1. Add a <link rel="manifest"> tag pointing to manifest.json
2. Add a service worker registration script at the bottom
3. Create manifest.json with name, short_name, icons, start_url, display: standalone, theme_color: '#0d0f0e'
4. Create sw.js that caches index.html and the Google Fonts/CDN resources for offline use
```

---

## Bulk Reset / End of Day

**Add an "End of Day" button that resets all pinkies counts:**
```
In breeding-room/index.html, add an "End of Day" button to the dashboard header.
On click, confirm with the user, then loop through all bins and set pinkies: 0,
log a 'reset' entry with today's date, and re-render the dashboard.
```
