# Training Dashboard (2026 ultra season; renamed from "Sangre 2026" on 10/27/26 after the race)

## What this is
A single-file training dashboard (`index.html`) hosted on GitHub Pages, used as a phone home-screen app. It covers Jason's Jul 6 – Nov 15, 2026 ultra season: Spartan Poconos → Spartan LATAM (CDMX) → Ragnar Rainier → Spartan NA Champs (Seattle, film only) → **Sangre de Cristo 100 (Sep 26–27, A-race, redemption after a mile-86 DNF in 2025)** → Spartan Blue Mountain (film only) → Rio del Lago 100 (Nov 7–8, fun race) → Cancun off week → Savage Race FL (film only).

Everything lives in `index.html`. No build step, no dependencies beyond Google Fonts. Keep it that way — single file is a hard requirement so it stays trivially hostable and phone-friendly.

## Architecture
- **Seasons (built 11/10/26)**: `W` is the 2026 season (Sangre → RDL, weeks 1–19, archived after Nov 15); `W27` is the 2027 Swiss Alps 100 season (week numbers restart at 1 on Nov 16, 2026). `SEASONS` lists them with header text (`kicker`, `sub`), `counters` ([date, label, hot]), `events` (next-event counter), `foot` and `packWeek`. Add new weeks to `W27`; add a future season as a new array plus a `SEASONS` entry. The page opens on the season holding today (else the next to start); a viewer's pick is remembered in localStorage `training-season-v1` only until the date-based current season changes. In the current season, weeks before this week fold into one "Past weeks (n)" row. The ribbon draws 34 px per week, scrolls sideways, auto-scrolls to this week, and builds its `aria-label` from the data. Day labels stay unique across seasons (2027 season ends Aug 2027), which the daily routine relies on.
- **Data**: the `W` / `W27` arrays at the top of the `<script>` block. One object per week:
  - `n` (week number), `s`/`e` (start/end dates, `YYYY-MM-DD`, Monday–Sunday),
  - `ph` (phase: `recovery | build | peak | taper | race | bridge | off`),
  - `t` (title), `load` (0–100, drives ribbon bar height), `f` (focus/coaching note),
  - `d` (days): arrays of `[label, type, title, detail, chip?]`
    - `label` = `"Mon 7/6"` format (the M/D part drives today-highlighting — keep it accurate)
    - `type` = `run | vert | climb | rest | race | travel | night | long` (drives the colored dot via `DOTC`)
    - `chip` (optional) = `RACE` or `FILM` badge
- **Ribbon**: SVG generated from `W` (`load` = bar height, phase = color, `race`/`peak` phases get summit flags). Clicking a bar opens that week.
- **Countdowns**: hardcoded event list inside the `counters` IIFE — update it if races change.
- **Current week detection**: date-based; auto-expands and scrolls on load.
- **Notes**: REMOVED 10/3/26 at Jason's request (unused). The per-week textareas, `notes.json` and the GitHub-token sync are gone; the two notes ever written were folded into the week 1 and week 4 focus text. The page now clears `sangre26-sync-token` on load. The old local caches `sangre26-notes-v2` and legacy `sangre26-notes` are left untouched in browsers — never delete them. Don't reintroduce a notes feature without asking.
- **Readiness snapshot**: `READY` const near the end of the script (`{date, hrv, lo, hi, status, recovery}`) renders Coros HRV/recovery tiles in the header. A daily scheduled routine pulls fresh numbers from the Coros MCP connector and commits an update; any session touching the repo should refresh it too. `status` must be the Coros assessment word (`low|below|normal|above`), not recomputed. Tiles auto-style as stale when `date` is >1 day old — never fake the date.
- **Data source**: Jason's Coros account is connected via MCP (sleep HRV, recovery, workouts). Pull real numbers instead of asking him to report them. Plan rule: HRV below range two mornings in a row → drop that day's quality work.
- **Equipment**: Jason has a 7-speed bike (not his preference). Use it only as: a zero-impact substitute when the HRV rule drops a quality day, active recovery when legs are trashed, and the core aerobic option in the post-Sangre recovery weeks. Never schedule it as added load in build weeks or near tapers.
- **Medical (standing, set 8/19/26)**: NO fibre supplements (psyllium etc.) in any plan or advice unless a doctor clears it. Two weeks of psyllium worsened bloating with no frequency gain; Jason has a GI referral pending (evaluating delayed gastric emptying / IBS-C / slow transit). GI toolkit that remains: low-residue final 24–48h before big efforts, warm liquid breakfast + morning routine as the clear-out trigger, reactive Imodium. Full history in the race repo's fueling-notes.md GI log.

- **Nutrition / weight loss (started Mon 11/30/26, Jason's request)**: daily calorie counting to lose weight the healthy way. Profile: 44 M, 168 cm; scale 170 lb evening 11/29 (Coros profile says 162 — stale); first morning weigh-in 11/30 sets the start. GOAL 155 lb (Jason reached it in 2025 but by under-eating — this time the floor and protein targets are non-negotiable). ~0.75 lb/week → about 155 by March/April, then hold it through the June–Aug race block. BMR ~1,600 (Mifflin at ~168 lb). Targets: base day ~1,800 cal; on run/hike days add back about half the watch's exercise calories; never under ~1,600 on any day; protein 130–150 g/day spread over 3–4 meals. Aim ~0.5–1 lb/week, judged on the weekly average of morning weigh-ins, not single days. No deficit during long runs (keep 250–300 cal/hr), and eat to maintenance on the day of and day after big efforts and race/event weekends (DEKA producing Dec 10–12 included). Back off the deficit if HRV runs below range several days, sleep tanks, or runs feel flat. Jason sends what he eats; estimate calories/protein, keep a running daily total, and note the day's total in that day's dashboard detail ("Food: ~X cal, Y g protein"). Morning report includes yesterday's total vs target. Medical rule still applies: no fibre supplements; food fibre is fine.

## Design system (do not drift)
- Dark theme only. Palette in `:root`: bg `#12141A`, cards `#1B1F27`/`#222733`, text `#E9E7E0`.
- Phase colors: recovery `#54B79A`, build `#E3A93C`, peak `#F07B3F`, taper `#6E96C9`, race `#E4584E`, bridge `#9B8FD6`, off `#8A8F9C`.
- Fonts: Barlow Condensed (display, uppercase), Barlow (body), IBM Plex Mono (dates/numbers).
- Flat surfaces, no gradients/shadows. Mobile-first (~380px), max-width 760px.
- Respect `prefers-reduced-motion`; keep visible focus styles; keep the SVG `aria-label` accurate if load values change.

## Likely tasks (in expected order)
1. **Mid-season plan adjustments** — after Poconos (Jul 11), CDMX (Aug 1), and especially Ragnar (Aug 21–22), Jason will report HRV/fatigue and request week edits. Edit only the affected `W` entries; keep `load` values honest so the ribbon stays truthful.
2. **Sangre contingency (week of Oct 19)** — if Sangre goes badly, weeks 16–18 get rewritten (RDL becomes social-pace, shorter, or dropped). The rule already in the footer: decide with data, not pride.
3. **Possible feature asks**: week-complete checkboxes, a post-Nov 15 winter-base block. Any new persisted state goes in its own localStorage key, try/catch-wrapped.
4. **Winter block (after Nov 15)** — extend `W` following the 2024–25 template: steady easy running, climbing 1–2x/week, progressive trail longs, explicitly guarding against the December post-race crater. **Add leg strength 2x/week (Jason, 10/11/26) as base for the Swiss Alps 100 — Aug 6, 2027 (~38 weeks after Nov 15):** squats, lunges, step-downs, split squats, single-leg RDLs, calf raises and tibialis raises (left front-of-ankle tendon flared at Sangre). Squats always leave him sore for days when done occasionally — start very light and keep it frequent so soreness fades after the first 2–3 sessions; never schedule heavy legs in the 48 h before a long run.

4b. **2027 summer anchors (Jason, 11/27/26):** World's Toughest Mudder (UK), Sat Jun 26–27, 2027 — producing/rabbiting, 40–50 mi over 24 h (counts as a huge time-on-feet weekend, hike-heavy, night included; ~6 weeks before Swiss Alps). Spartan Ultra World Championships, Morzine, Sat Jul 3, 2027 (confirmed). Week between: WTM Sat–Sun, Mon Jun 28 awards + bar crawl, Tue Jun 29 train from London to France, then rental car to Morzine over the rest of the week — running the Ultra course with an Insta360 for an obstacle video, ~5 weeks before Swiss Alps. Lead-in: flies out Tue Jun 22 (overnight), lands UK Wed Jun 23 morning; Tue–Thu are work/travel with no training; Fri Jun 25 course preview ~5 mi (counts as the shakeout). Morzine is the biggest Alps-specific effort and sits in the five-weeks-out slot (same spacing rule as Ragnar → Sangre). Build the June block around this double: taper-lite into WTM, treat WTM as easy-effort time on feet, recover 5 days, Morzine at controlled effort, then a recovery week before the final build/taper.

5. **Seasons restructure — DONE 11/10/26** (see Architecture). Original spec, approved by Jason 11/2/26: split `W` into seasons ("2026: Sangre → RDL" archived, "2027: Swiss Alps 100" current). Season switcher at the top, opens on the current season; ribbon, countdowns and legend follow the selected season. Past weeks in the current season collapse into one "Past weeks (n)" row; current week open, upcoming below. Ribbon becomes horizontally scrollable at a fixed bar width, auto-scrolled to this week. Readiness tiles, Jump button, routine and day logs unchanged. Remember the last-viewed season in its own try/catch-wrapped localStorage key. First 2027 weeks (3-week post-RDL recovery) go in from Nov 16; detail them after RDL based on recovery data.

## Plan invariants (do not "optimize" these away)
- The biggest training weekend sits **five weeks** before Sangre (Ragnar), not two — that spacing is the fix for the 2025 DNF. Don't add big efforts to weeks 9–11.
- Seattle (Sep 19) and Blue Mountain (Oct 17) are **filming only, hike effort** — never turn them into workouts.
- Taper percentages (−35%, −55%, race week minimal) and the 3-week post-100 recovery structure are deliberate.
- Fueling target on all long efforts: 250–300 cal/hr. Night sessions exist to rehearse the second night at Sangre.

## Verification before committing
- `node --check` the extracted script block (or open the file and check console).
- Confirm day labels' M/D values match the week's actual dates (today-highlight depends on it).
- Load the page with devtools date override at a mid-plan date to confirm current-week detection and countdowns.
