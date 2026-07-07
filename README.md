# 🛂 INSTRUCTIONS, PLEASE.

*A Papers, Please-style parody game for learning where Fabric Data Agent instructions belong.*

You are a routing officer at the **Ministry of Data Agents**. Instruction documents slide onto your desk one at a time — drag each one to the correct jurisdiction:

- 🗄️ **PREP FOR AI** — semantic model level (terminology, measure guidance, date defaults, filter logic)
- 🤖 **AGENT INSTRUCTIONS** — data agent level (source routing, tone, formatting, cross-source behavior)
- 🗑️ **THE SHREDDER** — anti-patterns (prompt injection, conflicting rules, instruction bloat)

Misroute a document and a pink **CITATION** slip prints out explaining exactly why — that's where the learning happens. Based on [Microsoft Learn: Semantic model best practices for Fabric data agents](https://learn.microsoft.com/en-us/fabric/data-science/semantic-model-best-practices).

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire game — self-contained HTML/CSS/JS, no build step |
| `scenarios.js` | **The editable question bank** — scenario, answer, reason |
| `README.md` | This file |

## Editing scenarios

Open `scenarios.js` and edit the list. Each entry looks like:

```js
{
  "scenario": "Use 'Order Date' as the default date field, not 'Ship Date'.",
  "answer": "prep",          // "prep" | "agent" | "denied"
  "reason": "Shown to the player as the explanation.",
  "category": "Date logic"   // optional — printed on the document header
}
```

Notes:

- The `answer` field is forgiving: `"Prep for AI"`, `"agent instructions"`, `"reject"`, `"neither"` all work.
- Keep JSON syntax (double quotes, commas between entries, no trailing comma after the last one).
- Invalid rows are skipped with a warning in the browser console, so a typo won't break the game.
- Coming from Excel? Keep columns `scenario | answer | reason | category`, then paste the rows into Claude/Copilot and ask it to convert them to this format — or use any CSV-to-JSON converter.

## Publish as a GitHub Pages site

1. Create a new GitHub repository (e.g. `instructions-please`).
2. Add all three files to the repository root and commit.
3. In the repo: **Settings → Pages → Source: Deploy from a branch → Branch: `main`, folder: `/ (root)` → Save**.
4. After a minute your game is live at `https://<your-username>.github.io/instructions-please/`.

To test locally, just double-click `index.html` — no server needed.

## Controls

| Action | Input |
|---|---|
| Route to Prep for AI | Drag left · `←` · `1` |
| Route to Agent Instructions | Drag right · `→` · `3` |
| Shred (deny) | Drag down · `↓` · `2` |
| Mute | `M` |

Works on mobile — drag with your finger or use the buttons.

## Credits

An unofficial fan-made parody homage to *Papers, Please* by Lucas Pope — no assets from the original game are used. Educational content adapted from Microsoft Learn documentation. Glory to the star schema.
