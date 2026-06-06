# Frostbite Facility Model Notes

Working note created: 2026-06-04

## Source

This note summarizes the additional Claude chat background supplied in:

```text
source-docs/facility-production-claude-chat.txt
```

It should be treated as operational context for the inventory app, not as final production math until confirmed against live Shopify order exports and current rack counts.

## Current Facility Shape

Breeding building:
- 270 active 70-series breeding bins.
- Each active breeding bin is modeled as 1 male + 7 females.
- Current active breeding female count: 1,890.
- Space still available for 168 additional 70-series bins.
- Those 168 open 70-series positions are intended for grow-out/grow-up, not nursery.

Nursery building:
- 186 55-series bins.
- Each 55-series bin can hold 2 mothers.
- 90 10-series bins.
- Each 10-series bin can hold 1 mother.
- Current nursery mother-slot capacity: 462 mothers.
- Nursery has no males.

## Correct Production Flow

1. A female lives in a breeding bin with a male and other females.
2. The confirmed planning average for the breeding phase is 18 days.
3. Females do not all become pregnant on the same day; the app should treat this as a rolling, staggered population.
4. A female is moved to the nursery roughly 1-3 days before birth, using 2 days as the planning average.
5. The litter is culled at the SKU target day if it is Pinky, Fuzzy, Pup, or Weaned.
6. The mother leaves nursery and enters vacation the same day her babies are culled.
7. If the litter reaches Weaned and is not killed as Weaned inventory, the babies leave the mother and move to grow-out.
8. The mother goes to a vacation bin for 7 days.
9. After vacation, the mother returns to breeding rotation.

Important correction:
- A mother does not necessarily remain in nursery until weaning.
- Day 21 is only the latest normal mother-with-litter point.
- If Pinkies are culled, the mother leaves nursery around 2 pre-birth days + Pinky cull age.
- If Fuzzies or Pups are culled, the same rule applies.
- Once babies are weaned, the mother is done with that litter regardless of whether those babies continue growing.

Floor-language rule:
- Zach and floor staff think in bins and physical movement, not data models.
- Use direct action labels like "Cull litter / move mother", "Move babies to grow-out", and "Start nursery litter".
- Avoid abstract labels like "Complete event" or "transition state".

## Post-Wean Grow-Out Flow

Babies that are not culled as Pinky, Fuzzy, Pup, or Weaned move into the 168 available 70-series bin positions in the breeding building.

These grow-out bins are used to bring inventory up to:
- Small
- Smedium
- Medium

Large and Jumbo are not primarily planned litter grow-out SKUs. They mostly come from colony management:
- Pulling extra females when the breeding population needs to be reduced.
- Retiring older breeding females.
- Retiring males.
- Occasional inventory-control culls.

The app should model Large/Jumbo differently from routine litter SKUs. They are stock outcomes from colony management, not a steady weekly baby-to-jumbo production line.

## Public SKU Set To Support

The public Frostbite rat product line currently lists 9 rat products:
- Pinky
- Fuzzy
- Pup
- Weaned
- Small
- Smedium
- Medium
- Large
- Jumbo

The public product pages emphasize gram-sorted, USA-bred, CO2-euthanized, flash-frozen, vacuum-sealed feeders, generally sold in 12/24/48 count packs.

Visible public gram ranges captured from the site:
- Pinky: 1-13g
- Fuzzy: 14-20g
- Pup: 21-30g
- Weaned: 31-45g
- Small: 46-80g
- Smedium: 81-120g
- Medium: 121-175g
- Large: 175-300g

Jumbo should remain configurable because the product was visible as sold out during review and the accessible page text did not expose the gram range in the same way.

Confirmed standard domestic feeder colony cull days from birth:
- Pinky: Day 5
- Fuzzy: Day 9
- Pup: Day 14
- Weaned: Day 21
- Small: Day 32, after babies move to grow-out at Day 21
- Smedium: Day 48, after babies move to grow-out at Day 21
- Medium: Day 63, after babies move to grow-out at Day 21
- Large/Jumbo: colony-management outcomes, not routine scheduled litter culls

SKU demand mix from actual 90-day Shopify review:
- Small: 25.8%
- Smedium: 15.0%
- Medium: 12.7%
- Weaned: 14.8%
- Pup: 10.2%
- Fuzzy: 9.3%
- Pinky: 2.3%
- Large: 7.7%
- Jumbo: 2.2%

## App Implications

The tracker should not only count animals in bins. It should track flow state.

Minimum lifecycle states:
- Breeding
- Pregnant / ready to move
- Nursery pre-birth
- Nursery nursing
- Culled to SKU
- Mother vacation
- Grow-out
- Breeder retained
- Colony-management cull
- Retired

Minimum entities beyond rooms/racks/bins:
- Mother cohort or female group.
- Litter.
- SKU target assignment.
- Cull event.
- Grow-out batch.
- Vacation occupancy.

The existing Claude prototype is a good visual rack/bin UI, but the real app needs event history and cohort movement so the facility can answer:
- How many mothers are in breeding, nursery, and vacation today?
- Which mothers/litters are due to move or cull today?
- How many rats are expected by SKU this week?
- Which grow-out bins are holding Small/Smedium/Medium-bound batches?
- How much nursery capacity is actually available?
- How many Large/Jumbo came from colony-management pulls?

## Planning Numbers From Claude Chat

The final working assumptions in the chat were:
- 18-day breeding phase.
- 2-day average pre-birth nursery move.
- 7-day vacation.
- 10 pups per litter.
- 90% survival.
- 1,890 active breeding females.
- 2,481 saleable rats/week estimated by the final sheet.
- About 129,000 saleable rats/year estimated by the final sheet.
- Nursery capacity is the known bottleneck: 462 mother slots against about 906 steady-state mother slots needed at full saturation.
- 168 grow-out bins appeared sufficient for Small/Smedium/Medium flow under the modeled SKU mix.

These are planning assumptions, not hardcoded app constants. The app should store them as editable operating assumptions and report actual observed throughput once enough data is collected.

## Product Direction

The practical app should be an operations console:
- Scan a QR label.
- See the bin, rack, room, current state, and assigned flow.
- Log movements and culls.
- Generate today's work list.
- Show nursery pressure and grow-out capacity.
- Compare actual production to target SKU demand.
- Keep Large/Jumbo as colony-management outcomes.

This is more than an inventory count. It is a rolling production flow tracker.
