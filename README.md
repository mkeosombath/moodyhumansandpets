# Moodmates

A daily mood log for you and your pets. Each day you log your own mood and each pet's (up to 4), then answer one small question. The year view shows every day as a blended tile, from your mood's color (top-left) to your pet's (bottom-right), so you can see when you two were in sync. Moods run from red (Rough) through yellow (Okay) to green (Great).

## Project brief (share this with your AI tool at the start of each session)

**What it is:** A small web app made of plain HTML, CSS and JavaScript pages, with no frameworks and no build step. `index.html` is the mood log. Every page shares one design system, `foundations.css`.

**Data:** Saved in the browser with localStorage under the key `moodmates:v1`. The shape is:

```
{
  profile: { name, pet, petType },          // petType: dog | cat | bunny | other
  entries: { "YYYY-MM-DD": { me: 1-5, pet: 1-5, q, a, updatedAt } },
  recentQ: [ ...recent questions, so they don't repeat ],
  routines: [ { id, name, cadence, since, past?, pet } ],  // care to-dos; pet = pet id or 'all' (shared)
  care: { "YYYY-MM-DD": { routineId: completedAtMs } },
  pets: [ { id, name, type, color } ],          // up to 4 pets
  petMoods: { "YYYY-MM-DD": { petId: 1-5 } }    // every pet's mood per day
}
```

**Mood scale:** 1 Rough, 2 Meh, 3 Okay, 4 Good, 5 Great. The colors are CSS variables `--m1` to `--m5`.

**Questions:** The `QUESTIONS` object has four decks: `low`, `mid`, `high`, and `split` (when you and your pet had very different days). `{pet}` and `{name}` get filled in automatically.

**"In sync":** You and your pet's moods are within one step of each other.

**Visual direction:** Calm and editorial, matching our earlier onboarding work. Warm off-white background (`#FAF6F1`), condensed serif headlines (Instrument Serif), Inter for body text, raspberry pill buttons (`#B84E6B`), a pastel mood palette, thin 1px borders, pill chips, and no shadows. Mood faces are simple line drawings with ears that match the pet type.

**Design rules:**
- Each feature is one self-contained `.html` page that links `foundations.css`.
- Change colors, fonts and shared components in `foundations.css`, never per page. See `CLAUDE.md` → "Adding a new page".
- Don't change the data shape without a migration, or existing entries will break.

## Roadmap

- [x] MVP: daily log, question deck, year view, sync score, backup and restore
- [x] Hosted on GitHub Pages
- [x] Care to-dos and care streaks
- [x] Multiple pets
- [ ] Photos on entries
- [ ] Filter the year view (just you, just your pet, only in-sync days)
- [ ] "On this day last year" memories
- [ ] Shared circle with friends (needs a backend like Supabase)

## Run it locally

Double-click `index.html` to open it in your browser. That's it.

## Put it online

It's live on GitHub Pages: https://mkeosombath.github.io/moodyhumansandpets/

How it was set up:

1. Create a GitHub repo and add the project files. GitHub Desktop is the easiest way.
2. Pick a host:
   - **GitHub Pages:** in the repo, go to Settings → Pages → Deploy from branch → `main`. Your site appears at `yourname.github.io/repo-name`.
   - **Netlify or Vercel:** sign in with GitHub, import the repo, and deploy. You'll get a preview link for every pull request, which works well for design reviews.
3. Every change you push to `main` goes live automatically.

**Note:** Each visitor's entries are saved only in their own browser. Anyone who opens your site gets their own private log.
