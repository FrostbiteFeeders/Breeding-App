# QR Label Printing Guide

---

## Recommended Hardware

**Brother QL-800** — USB label printer
- Amazon: https://www.amazon.com/dp/B01N49R9KP
- Prints at 300 dpi, auto-cuts labels, no ink/toner needed

**Upgrade (wireless):** Brother QL-1110NWB — Bluetooth + WiFi, print from phone

---

## Recommended Label Rolls

| Roll | Size | Best For |
|---|---|---|
| DK-1204 | 0.66" × 2.1" | Small rack labels, tight spaces |
| DK-11218 | 1" × 1" square | QR-only dot labels |
| DK-1201 | 1.1" × 3.5" | Full label with QR + bin ID + stats |
| DK-2213 | 2.4" continuous film | Waterproof/laminated custom cut |

For breeding rooms, **DK-2213 continuous film** is best — cut to 1.5"–2" length and it resists moisture and bedding dust.

---

## Printing Labels from the App

1. Open a bin's detail page (click any bin card)
2. Tap **🖨 Label** in the top-right corner
3. The print view shows a formatted label with:
   - Bin ID in rack color
   - QR code (encodes the direct URL to this bin)
   - Current counts (males, females, pinkies, etc.)
   - Last updated timestamp
4. Click **🖨 Print** or use `Ctrl+P` / `Cmd+P`
5. Select your Brother QL printer
6. Set paper size to match your label roll

---

## Batch Printing All Labels

To print all 360 breeding room labels or all 260 maternity labels at once, ask Codex to generate a batch print page:

> *"Create a batch-print page that loops through all bins in breedingRoom_v2 localStorage and renders a grid of all 360 labels suitable for printing on DK-1201 label sheets"*

---

## Label Placement

```
┌─────────────────────────────────┐
│  RACK WIRE                      │
│  ↑ Label goes here (above bin)  │
├─────────────────────────────────┤
│                                 │
│         BIN CONTENTS            │
│                                 │
└─────────────────────────────────┘
```

**Recommended mounting:**
- Adhesive-backed cable label holders zip-tied to rack wire (survives bin swaps)
- Or laminated label in a small plastic sleeve clipped to rack

---

## Label Durability Tips

- Print on DK-2213 **film** tape (not paper) for moisture resistance
- Laminate paper labels with a handheld laminator before cutting
- Wipe with dry cloth only — no wet cleaning on labels
- Replace labels every 6 months in high-humidity environments
