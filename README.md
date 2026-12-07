# BA New Media and Digital Communication: Assessment Planner

A single-page site that maps every assessment on the programme, checks that skills build from Year 2 to Year 4, and flags repetition. Convenors use it to propose changes to their own module, and everyone sees each other's proposals live.

## The tabs

- **Your module** (opens first): pick your module, change its assessments, check the learning outcomes, and press "Save to the shared map".
- **Whole programme**: every module and assessment, with clashes and repeated outputs flagged.
- **Skills journey**: each skill as a line from Year 2 to Year 4. A red gap means a year where nothing assesses it.
- **Learning outcomes**: each module's outcomes, placed on Bloom's ladder and matched to skills.
- **Detailed editor**: the full editor, including loading the "one possible version" for a module.

## How saving works

Proposals are stored in a Supabase table called `proposals`. Anyone with the site can read proposals and add new ones, but nobody can change or delete a proposal from the site. Each new save is added as a new row, and the map shows the latest proposal for each module. Open pages check for new proposals every few seconds, so changes appear for everyone during a session.

If the site cannot reach Supabase, a "Copy as a backup" button appears so the proposal can be pasted into the group chat instead.

## Setting up

1. **Supabase.** Create a project. In the SQL editor, run `supabase_setup.sql` once. Copy the Project URL and the anon public key from Settings, API.
2. **The site.** In `index.html`, near the line `const SB = { url: "", key: "" };`, fill in the URL and anon key. The anon key is designed to be public; the table's policies only allow reading and adding.
3. **GitHub Pages.** Upload `index.html` and this README to the repository. Under Settings, Pages, choose "Deploy from a branch", branch `main`, folder `/ (root)`.
4. **Keep-alive.** Add `.github/workflows/keep-supabase-alive.yml`. On the GitHub website, use Add file, Create new file, and type that full path, because uploading a hidden `.github` folder often fails. Then add two repository secrets under Settings, Secrets and variables, Actions: `SUPABASE_URL` and `SUPABASE_ANON_KEY`.
5. **Test.** Under Actions, run "Keep Supabase alive" by hand and check it reports HTTP 200. Save a test proposal on the site, check it appears in the Supabase table, then delete the test row in the dashboard.

## Keeping it running

Free Supabase projects pause after a week without activity. The workflow queries the table every three days to prevent that. GitHub also switches off scheduled workflows in a repository with no commits for 60 days, so the workflow commits a small `.github/heartbeat.txt` file once a month.

## Managing proposals

Edit or delete rows in the Supabase dashboard. To start fresh after a session, run `delete from public.proposals;` in the SQL editor.

The older route still works: on the Detailed editor, "Programme Director only: import submissions" accepts pasted proposals, and "Download data" saves them as `proposals.json`, which the site also reads if it sits next to `index.html`.

## Editing the base data

Module details and current assessments are in the `DATA` list in `index.html`. Each assessment is one line:

`A("Name", "type", weight, "size", ["skill codes"])`

Types: essay, reflection, production, portfolio, strategy, presentation, group, build.
Skill codes: W critical writing, P production, R reflection, S strategy and planning, D data and analytics, O oral presentation, C collaboration.

Outputs (used for clash checks) are in the `FMT` table below `DATA`. Learning outcomes are in the `LOS` list. Outcome levels and skill matches are worked out from keywords and are approximate. The "one possible version" is in `IDEAL`.

To reuse the tool for another programme, replace `DATA`, `FMT`, `LOS` and `IDEAL`.
