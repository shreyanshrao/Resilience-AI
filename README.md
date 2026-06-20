# Resilience Builder

An AI-powered **supply-chain war-gaming** app for procurement and supply-chain leaders. Practice
disruption response, quantify every trade-off, and build rehearsed mitigation playbooks — before a
real disruption hits.

**Runs with nothing but a web browser and Claude Cowork.** No Docker, no Python, no Node, no editor,
no API key. New here? Read **[START-HERE.md](START-HERE.md)**.

---

## What's in this project

| Item | What it is |
|---|---|
| **`web-app/index.html`** | The full app. Double-click to open in any browser — works offline, with a complete simulation and scoring engine built in. |
| **`web-app/cowork-data.js`** | The bridge Claude Cowork writes to. Holds AI-generated scenarios and an optional coaching note. |
| **`cowork/`** | [`COWORK-GUIDE.md`](cowork/COWORK-GUIDE.md) (how the AI engine works + prompt cookbook) and [`SCENARIO-SCHEMA.md`](cowork/SCENARIO-SCHEMA.md) (the format Cowork follows when generating). |
| **`docs/`** | The concept-to-deployment execution blueprint (Word): PRD, architecture, data model, AI engine, security, roadmap. |

---

## 1 · Run it

Open **`web-app/index.html`** in your browser (double-click it). It works fully offline and includes:

- **Run Simulation** — immersive disruption scenarios with 4–6 decision options, each showing Cost /
  Lead-time / Service / Risk impact *before* you commit; second-order consequences; live metrics; an
  end-of-scenario Resilience Score and mitigation playbook.
- **War-Game Lab** — run one disruption under three strategic postures (Lean, Buffered, Agile) and
  compare outcomes side-by-side.
- **Supplier Risk Profiler** — score a supplier across five risk dimensions → composite /25 + risk tier.
- **Maturity Assessment** — benchmark resilience across five dimensions → maturity index + roadmap.
- **Cowork Studio** — generate fresh AI scenarios and get coaching, powered by Claude Cowork.
- **Playbooks & History** — every run's playbook and your score trend, saved in your browser.

Your progress is stored locally in your browser. No account, no server.

## 2 · Claude Cowork is the AI engine

Instead of a paid API or a local model server, **Claude Cowork generates content directly into
`web-app/cowork-data.js`**, which the app loads. The loop:

1. In the app's **Cowork Studio**, copy a prompt (pre-filled with your industry/region).
2. Paste it into the Claude Cowork chat and send.
3. Reload the app — fresh scenarios appear in Run Simulation, badged **✦ Cowork**.

Full details and ready-to-paste prompts: **[cowork/COWORK-GUIDE.md](cowork/COWORK-GUIDE.md)**.

## 3 · Blueprint

The full execution blueprint (Word) is in **[`docs/`](docs/)** — concept, architecture, data model,
AI engine design, security, and roadmap.

---

## Scoring model

```
Resilienc