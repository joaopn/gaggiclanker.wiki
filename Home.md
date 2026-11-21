gaggiclanker is a self-hosted archive and analyst for a GaggiMate espresso machine. The machine is a small buffer that deletes its oldest shots when its storage runs low; gaggiclanker is the place that keeps them. One press of **Sync** brings in every shot, the machine's notes and its profiles into one SQLite file. Each shot gets curves and deterministic checks, and you judge it. Shots are grouped into versioned **Recipes** (bean, grinder, profile, grind, dose, yield) whose versions carry predictions you grade. The profiles live in one list that a sync can make the machine match. A language model you choose reviews a shot when you ask and talks a Recipe through, but it only ever *proposes*; you decide. It all runs as one container next to the machine, and nothing happens on a timer.

```mermaid
flowchart LR
  M["GaggiMate<br/>(display board)"] -- "Sync: shots, notes, profiles" --> A[("gaggiclanker<br/>one SQLite file")]
  A -- "profile list, only with Writes on" --> M
  A <--> UI["Browser UI"]
  A <--> LLM["Language model<br/>(your provider)"]
```

| Page | What it covers |
|---|---|
| [Architecture](Architecture) | The one process, its layers, what runs where, and the decisions that shape all of it |
| [Sync and the archive](Sync-and-the-archive) | What pressing Sync does, how shots are stored and filed, importing exports, and the firmware quirks the sync is built around |
| [Recipes and versions](Recipes-and-versions) | How a Recipe dials in a bean: versions, predictions and outcomes, the spread, going back, dead ends, archiving |
| [Profiles and the machine](Profiles-and-the-machine) | The profile list, how a sync makes the machine match it, conflicts, names, duplicates and pins |
| [Machine safety](Machine-safety) | Everything that can reach the machine, the Writes switch, and the four layers every profile write passes |
| [Shot checks and review](Shot-checks-and-review) | The Curve check (signatures and warnings) and the model's review of one shot, and why they are two columns |
| [Chat and proposals](Chat-and-proposals) | The three kinds of conversation, the tools each has, proposals only a person accepts, insights, Find patterns and the starting-point wizard |
| [Language models](Language-models) | The providers, how credentials are kept, how calls run in the background and fail safely |
| [Configuration and data](Configuration-and-data) | Where configuration lives, optional sign-in, backup, restore, reset and database upgrades |
| [Development and testing](Development-and-testing) | The fake machine, the firmware simulator, the test shape and the gates a change owes |
