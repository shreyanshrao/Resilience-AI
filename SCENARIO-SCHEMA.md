# Scenario Schema — for generating Resilience Builder content

Claude Cowork reads this file to generate valid scenarios. Scenarios are appended to the
`scenarios` array in **`web-app/cowork-data.js`**. The app validates each one on load and
**silently skips** anything malformed, so follow this exactly.

---

## The scoring model (why scores matter)

A player's resilience score for a scenario is the weighted average of their chosen options' sub-scores:

```
Resilience Score = Cost Efficiency × 0.30
                 + Service Level   × 0.30
                 + Lead-Time Mgmt  × 0.20
                 + Risk Reduction  × 0.20      → 0–100
```

Every option carries a `scores` object — four values from **0 to 100 where higher is better** —
plus display "impact" numbers the player sees *before* choosing. Design genuine trade-offs:
the cheapest option should not also be the safest, and the safest usually costs more or adds lead time.

---

## Scenario object

```js
{
  id: "climate-flood",          // unique, lowercase-hyphen slug. Optional (auto-derived from type).
  type: "Climate Flood Shock",  // REQUIRED. Short title shown everywhere.
  focus: "climate",             // free-text tag (logistics, supplier, trade, material, demand, cyber, climate…)
  difficulty: 2,                // 1 (easy) … 3 (hard). Drives the escalation order.
  supplier: "Delta Components",  // the named supplier/partner in the story
  component: "molded enclosures",// what they supply
  city: "—",                    // optional place name; use "—" if not needed

  metrics: {                    // the situation dashboard the player sees
    invDays: 12,                // days of safety stock (integer)
    po: "$2.7M",                // outstanding purchase orders (string, your formatting)
    skus: 38,                   // affected SKUs (integer)
    window: 21,                 // decision window in days (integer)
    fin: ["$2.0M", "$6.5M"]     // [low, high] estimated financial impact (two strings)
  },

  // The opening narrative. You may use these tokens — the app fills them in:
  //   {SUP}=supplier  {COMP}=component  {GEO}=player's region  {IND}=player's industry
  //   {PO}=metrics.po  {INV}=metrics.invDays  {SKU}=metrics.skus  {WIN}=metrics.window
  //   {CITY}=city  {FINLO}/{FINHI}=fin[0]/fin[1]
  narrative: "Record flooding has shut {SUP}'s plant supplying {COMP} across {GEO}. You hold {INV} days of stock against {PO} of open orders.",

  rounds: [                     // 1–3 rounds. TWO is the norm.
    {
      id: "r1",
      prompt: "Flooding halts your supplier. Protect the next 3 weeks.",
      options: [                // 4–5 options per round; MINIMUM 2 or the round is dropped
        {
          key: "reroute",                       // short unique key within the round
          label: "Shift volume to your qualified backup plant",
          note: "What the player should weigh before choosing.",       // shown on the card
          outcome: "Backup plant absorbs ~70% of volume within a week at a premium.", // shown after choosing
          insight: "Pre-qualified backups turn a crisis into a cost event.",          // optional extra tip
          cost: 14,        // % cost change   (+ = worse / more expensive)
          lead: -4,        // lead-time days  (- = faster / better)
          service: 8,      // % service change (+ = better)
          risk: "Reduced", // one of: "Reduced" | "Neutral" | "Elevated" | "Critical"
          scores: { cost: 60, service: 80, lead: 70, risk: 86 }   // each 0–100, higher = better
        }
        // … 3–4 more options …
      ]
    }
    // … optionally a second round …
  ],

  bestPractices: [              // 3–4 takeaways shown in the player's playbook
    "Pre-qualify a backup plant for critical molded parts.",
    "Map flood/climate exposure of Tier-1 sites and hold risk-based buffers."
  ]
}
```

---

## Field rules the app enforces

- `type` is **required**. No type → the scenario is skipped.
- Each round needs **at least 2 valid options** (an option is valid if it has a `label`). Rounds with fewer are dropped; a scenario with no surviving rounds is skipped.
- `risk` must be exactly one of `Reduced`, `Neutral`, `Elevated`, `Critical` (else it defaults to `Neutral`).
- `scores.{cost,service,lead,risk}` are clamped to 0–100. Missing values default to 55.
- Display impacts are clamped: `cost` to [-50, 60], `lead` to [-60, 60] (rounded), `service` to [-40, 40].
- `metrics.fin` must be a 2-item array of strings; otherwise it defaults to `["$1.0M","$5.0M"]`.
- Duplicate `id`s are automatically de-duplicated (a suffix is added).

---

## Design guidance for believable scenarios

- Include one **"do nothing / wait"** option per round — it should be cheap on cost but score poorly on service and risk (usually `Critical`).
- Include at least one **structural fix** (dual-sourcing, nearshoring, reserved capacity) — higher cost/lead but the best `risk` score.
- The **optimal path** (the app computes it as the highest-composite option each round) should be a defensible "right answer," not obvious from cost alone.
- Round 2 should escalate or reveal new information ("the closure will last 6+ weeks", "a second supplier is now congested").
- Keep `narrative`, `prompt`, `outcome`, and `insight` concise and concrete — one or two sentences each.

---

## Coaching note (optional)

To leave the player a note on their dashboard, set the top-level `coaching` field in `cowork-data.js`:

```js
coaching: {
  title: "Your sweet spot: buy time, then fix the structure",
  body: "Across your last runs you defend service well but under-invest in risk reduction. Next time, spend one round buying runway (air bridge, forward buy) and the next round on a structural fix (dual-source, nearshore)."
}
```

Set `coaching: null` to remove it.
