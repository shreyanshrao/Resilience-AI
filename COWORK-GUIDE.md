# Claude Cowork Guide — Resilience Builder

This app is **Cowork-native**: it runs in your browser with zero install, and Claude Cowork is its AI engine. This guide explains how that works and gives you copy-paste prompts.

---

## How the AI engine works

The classic way to add "live AI" to an app needs a server, a database, a local model or a paid API key. This project removes all of that. Instead:

```
You ──ask──▶  Claude Cowork  ──writes──▶  web-app/cowork-data.js  ──loaded by──▶  the app in your browser
```

- **Claude Cowork is the generator and the coach.** It writes content directly into one file.
- **`web-app/cowork-data.js` is the bridge.** The app reads it on load. It works even when you just double-click `index.html` (no server required), because it's loaded as a script, not fetched over the network.
- **The app is the player.** It validates whatever Cowork wrote, folds new scenarios into the library, and shows any coaching note.

Nothing else is touched. Your built-in scenarios, your saved play history (kept in your browser), and `index.html` are never modified by these prompts.

> **Golden rule:** after Cowork edits `cowork-data.js`, **reload the app** (Ctrl/Cmd + R). The app only reads the file at load time.

---

## Prompt cookbook

Copy any of these into the Claude Cowork chat. (The app's **Cowork Studio** screen also has these as one-click "Copy" buttons, pre-filled with your industry and region.)

**Generate fresh scenarios**
> Read cowork/SCENARIO-SCHEMA.md, then generate 3 fresh, realistic supply-chain disruption scenarios for my Resilience Builder app, tailored to [INDUSTRY] sourcing from [REGION]. Match the schema exactly and append them to the `scenarios` array in web-app/cowork-data.js. Keep what's already there.

**Make them harder**
> Generate 3 escalation-level-3 scenarios — multi-tier failures, tighter inventory, bigger financial exposure. Follow cowork/SCENARIO-SCHEMA.md and append to web-app/cowork-data.js.

**Coach me on a run** (copy the run summary from the app's debrief screen first, or from Cowork Studio)
> Act as my supply-chain resilience coach. Here is my run: [PASTE]. Assess my decisions, name the single highest-leverage change, and write a 2-3 sentence coaching note saved as the `coaching` object in web-app/cowork-data.js.

**Theme a set**
> Generate 3 scenarios themed around climate / extreme-weather disruption for a food & beverage supply chain. Follow cowork/SCENARIO-SCHEMA.md and append to web-app/cowork-data.js.

**Validate / fix**
> Validate web-app/cowork-data.js against cowork/SCENARIO-SCHEMA.md. Fix anything malformed so every scenario loads in the app.

**Reset**
> Reset web-app/cowork-data.js to its empty default: remove generated scenarios and any coaching note, but keep the `window.RB_COWORK` structure and the header comments intact.

---

## What "good" looks like

A scenario Cowork generates will appear in **Run Simulation** with a **✦ Cowork** badge. A coaching note appears as a card on the **Command Center** dashboard and in **Cowork Studio**.

If something doesn't show up, it almost always means the JSON didn't match the schema — the app silently skips invalid entries rather than crashing. Use the **Validate / fix** prompt above.

---

## For Claude Cowork (instructions when editing this project)

When the user asks for scenarios or coaching:

1. Read `cowork/SCENARIO-SCHEMA.md` for the exact object shape and validation rules.
2. Edit **only** `web-app/cowork-data.js`. Never edit `index.html` or the built-in scenario data.
3. Preserve the `window.RB_COWORK = { ... }` structure and the header comment block.
4. **Append** to the existing `scenarios` array unless the user explicitly asks to replace or reset.
5. Every option must include all four `scores` (cost, service, lead, risk), each 0–100, where higher is better. Make the trade-offs realistic: the cheapest option should not also be the safest.
6. Keep generated scenarios distinct from the five built-ins (Port Closure, Tier-1 Supplier Insolvency, Tariff & Trade Shock, Critical Material Shortage, Demand Surge).
7. After editing, confirm the file is valid JavaScript and tell the user to reload the app.
