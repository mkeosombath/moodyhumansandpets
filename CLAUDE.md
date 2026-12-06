# CLAUDE.md: Moodmates

Context for Claude Code. Read this at the start of every session.

## Who we are

We're two product designers building our first "vibe coded" project together. The goal is to learn the full process, from idea to code to GitHub to a live website, and to end up with something fun we actually use.

**How to work with us:**
- We're comfortable with design and new to code and git. Explain what you're doing in plain language, especially git, hosting, and anything in the terminal.
- Make small, reviewable changes. Before a big change, briefly say the plan and wait for a go-ahead.
- After a visual change, tell us what to look at in the browser.
- We care a lot about visual polish and interaction details, so treat design feedback as seriously as bugs.

## The product

**Moodmates** is a daily mood log for you and your pet.

- Each day, you log **your mood and each pet's mood** (5 levels: 1 Rough, 2 Meh, 3 Okay, 4 Good, 5 Great). You can have **up to 4 pets**.
- Then you answer **one question**, matched to how the day went (see "Question decks").
- The **year view** shows each day as a **blended tile**: a diagonal gradient from your mood's color (top-left) to your pet's (bottom-right). With several pets, pet chips above the grid pick which pet to compare with. Tap a day to see the details or edit it.
- **"In sync"** means the two moods are within one step of each other. There's a sync score per month and for the year.
- First-run setup is a **two-step flow**: your name, then each pet's name and type (dog, cat, bunny, or other), with "+ Add another pet". Pet type changes the ears on the mood faces.
- Settings include renaming, adding, editing and removing pets (removing a pet removes its own care to-dos; its past moods stay in the data), **download backup** and **restore backup** (JSON), and erase everything.

### Decisions we've made
- **Solo version first.** There's no backend yet. Data lives in the browser's localStorage, so each visitor gets their own private log.
- **Friends view comes later** as a "shared circle": you create a circle, share a code, and friends join. It'll probably use Supabase. **Privacy rule for that:** sharing is opt-in, and by default friends see mood colors only, never journal answers.
- Plain HTML, CSS and JS: **no framework, no build step.** Each feature is **one self-contained `.html` page** that links the shared `foundations.css`. If a page outgrows a single file, propose a split and wait for our OK.

## Pages and files

| File | What it is |
|---|---|
| `foundations.css` | The shared design system: color and font variables, plus shared components. **Every page links it.** |
| `index.html` | The app: setup, Today (moods, question, **care to-dos**), Year (mood grid, **care streaks**), Settings. |
| `explorations/` | Original design explorations, kept as reference. **Not** the source of truth for styling. |

**Adding a new page:**
1. Start the page with `<link rel="stylesheet" href="foundations.css" />` before its own `<style>`.
2. Use the shared components first (`.card`, `.btn`, `.btn.block`, `.btn.ghost`, `.small-btn`, `.chip`, `.pill`, `.badge`, `.check`, `.avatar`, `.pet-chips`, `.add-btn`, `.field`, `.tab`, `.icon-btn`, `.display`, stepped-flow pieces, `.toast`). Only write page-specific CSS for things that don't exist yet.
3. Use the variables (`var(--accent)`, `var(--line)`, `var(--display)` and so on). **Never hardcode a hex color or font name in a page.**
4. When adapting an exploration with a different look, keep its **structure and interactions** but restyle it to these foundations. If it needs a genuinely new pattern, add it to `foundations.css` so every page can use it, and tell us.
5. If the feature stores data, add it as a **new section** inside `moodmates:v1` (like `routines` and `care`), so backup and restore cover it. Give older saves and backups a default for that section when they load (a migration), and never change the shape of an existing section.

## Code map (`index.html`)

- **Storage:** localStorage key `moodmates:v1`. The `load()` and `persist()` functions are wrapped in try/catch, and a banner shows if saving fails.
- **Data shape.** Don't change it without a migration, or existing entries will break:
  ```
  {
    profile: { name, pet, petType },          // petType: dog | cat | bunny | other
    entries: { "YYYY-MM-DD": { me: 1-5, pet: 1-5, q, a, updatedAt } },
    recentQ: [ ...last 12 questions asked, to avoid repeats ],
    routines: [ { id, name, cadence, since, past?, pet } ],  // care to-dos; since = day added; past = old schedules; pet = pet id or 'all'
    care: { "YYYY-MM-DD": { routineId: completedAtMs } },
    pets: [ { id, name, type, color } ],            // up to 4; color 1-4 → var(--pet1..4)
    petMoods: { "YYYY-MM-DD": { petId: 1-5 } }      // every pet's mood per day (the source of truth)
  }
  ```
  `profile.pet` / `petType` and `entries[day].pet` still hold the **first pet**, so older code and backups keep working. Each routine has `pet`: a pet id, or `'all'` for a shared to-do (one check covers every pet). `migrate()` brings older saves and backups up to date: the one pet becomes `pets[0]` (id `p1`), its moods are copied into `petMoods`, and to-dos without a pet go to the first pet.
  Date keys use the **local** date (`toKey()`), not UTC.
- **Question decks:** the `QUESTIONS` object has four decks: `low` (average mood ≤ 2), `mid`, `high` (average ≥ 4), and `split` (moods 3+ steps apart). `{pet}` and `{name}` are filled in by `fill(q, pet)`. With several pets, `vibe()` picks the deck and the pet: `split` if any pet is 3+ steps from you (that pet fills `{pet}`), otherwise from your mood and the pets' average (the closest pet fills `{pet}`). A question is picked once everyone's mood is in. If the vibe changes before anything's written, it swaps automatically. Users can shuffle.
- **Care to-dos:** `cadence` is `{ kind: 'daily' }`, `{ kind: 'everyOtherDay', anchor }` or `{ kind: 'days', weekdays: [0-6] }` (0 = Sunday). `isDue()`, `nextDue()` and `cadenceLabel()` hold the rules. A to-do is never due before its `since` day. When a schedule changes, the old one is saved in the optional `past: [{ cadence, until }]` list and `cadenceOn(r, day)` picks the right one, so streak history isn't rewritten. Older to-dos without `past` work as-is. The Today card (`renderCare()`) counts only tasks due that day (plus extra ones you checked). The editor modal is `#careEdit`; the "Care streaks" week grid on the Year view is `renderStreaks()`. Saves from before care to-dos get `defaultRoutines()`.
- **Faces:** `face(level, petType)` draws inline SVG line faces. Pass a pet's `type` for a pet face with matching ears; leave it out for you.
- **Pets:** `renderPetEditor()` is the pet list used by setup step 2 and Settings. `renderPetChips()` draws the pet filter chips (hidden with one pet) on the care card and the Year view. `avatar(pet)` draws the initial circle. With one pet, the app looks exactly like the single-pet version. With an odd number of mood cards (you + 2 or 4 pets), your card spans the top row so the pets pair up below. A **saved day always shows its question and answer** on Today, even if its pets were removed since; it can be updated without picking moods for the current pets.
- **Views:** setup (`#setup`), today (`#todayView`), year (`#yearView`), settings modal (`#settings`).
- Any user text that goes into innerHTML must go through `esc()`.

## Visual direction

The style matches our earlier onboarding work: calm, editorial and warm.

- Background `#FAF6F1`, cards white with a **1px border** `#E6DDD3`, **no shadows**, 24px radius.
- **Headlines:** Instrument Serif (a condensed serif), large. **Body:** Inter. Both load from jsDelivr (Fontsource).
- **Primary action:** raspberry `#B84E6B`, a full-width pill button.
- **Chips:** pill outlines. The selected chip is filled ink `#231F20`.
- **Stepped flows** have a back chevron, "Step X of Y," and progress bars (filled ones in raspberry).
- **Mood palette** ("Clear steps", red → yellow → green): `--m1 #F3BDB6` Rough, `--m2 #F1C08F` Meh, `--m3 #E9CD6E` Okay, `--m4 #A8CB7E` Good, `--m5 #6FAE8A` Great. Each step is a little deeper than the last, so the scale still reads with red–green colour blindness. Keep that if you tweak it (check with the colour-blind preview in `explorations/mood-palettes.html`).
- **Day tiles** are a "hue blend": `splitBg()` draws a 135° gradient in the OKLCH color space (15% → 85%), so red → green passes through yellow, not grey. Browsers without OKLCH gradients get a plain gradient.
- All colors and fonts are CSS variables in `:root` at the top of **`foundations.css`**. Change them there, not inline or per page.

## Workflow

- We both work in this GitHub repo. **Work on a branch** (e.g. `year-filters`) and open a pull request into `main`. Don't commit straight to `main` unless we say so.
- Write clear commit messages and tell us what you committed.
- Hosting is **GitHub Pages**, which deploys `main` automatically. Pull requests don't get preview links, so review a branch locally (below) before merging.
- To test locally, open `index.html` in a browser. To test with the fonts loading properly, run a local server: `python3 -m http.server` then visit `http://localhost:8000`.

## Roadmap

- [x] MVP: two-step setup, daily log, question decks, year view, sync score, backup and restore
- [x] Get it hosted: GitHub Pages at https://mkeosombath.github.io/moodyhumansandpets/
- [x] Care to-dos on Today + care streaks on Year, built on `foundations.css`
- [x] Multiple pets (up to 4): mood per pet, per-pet or shared care to-dos, Year view compares with one pet at a time
- [ ] Photos on entries
- [ ] Year view filters (just you, just your pet, only in-sync days)
- [ ] "On this day last year" memories
- [ ] Shared circle with friends (Supabase; opt-in, moods only by default)
