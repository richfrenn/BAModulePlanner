# BA New Media and Digital Communication: Assessment Map

A single-page site that shows every assessment on the programme, checks that skills build from Year 2 to Year 4, and flags repetition. Four tabs: Map (with clashes), Skills journey, Learning outcomes, and Change your module. Convenors use Change your module to send their assessments and proposed changes.

## Put it on GitHub Pages

1. Create a new repository on GitHub, for example `nmdc-assessment-map`.
2. Upload `index.html` (and this README).
3. Go to Settings, then Pages. Under Source choose "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
4. After a minute the site is live at `https://<your-username>.github.io/nmdc-assessment-map/`.

## Collecting convenor proposals

1. Convenors make their change in Change your module (drag skills, types and outputs onto assessments, set weights with the sliders) and press "Email to Richard". The email has a readable summary and a line of code at the bottom.
2. On Change your module, open "Programme Director only: import submissions", paste the email in and press Import. The proposal appears on the map under Convenor proposals.
3. When you have imported a batch, press "Download data". This saves `proposals.json`.
4. Upload `proposals.json` to the repository next to `index.html`. Everyone who opens the site will then see the imported proposals.

## Editing the base data

Module details and current assessments are in the `DATA` list near the bottom of `index.html`. Each assessment is one line:

`A("Name", "type", weight, "size", ["skill codes"])`

Types: essay, reflection, production, portfolio, strategy, presentation, group, build.
Skill codes: W critical writing, P production, R reflection, S strategy and planning, D data and analytics, O oral presentation, C collaboration.

Outputs (used for clash checks) are set per assessment in the `FMT` table just below `DATA`.

Learning outcomes for each module are in the `LOS` list. Each outcome is placed on Bloom's ladder by its main verb, and matched to skills by keywords; both are approximate.

To reuse the tool for another programme, replace `DATA`, `FMT`, `LOS` and `IDEAL` with that programme's modules.
