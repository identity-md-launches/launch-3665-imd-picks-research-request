# IMD PICKS — Stage 1 of 3: Statistics Specialist Report

Request: 3 NBA events, times UTC. This stage estimates probabilities from statistics only. It does not price markets, compute EV or give verdicts. Those belong to the market specialist and the final reviewer.
Data pulled: 2026-12-05 (UTC), roughly 21:30–22:00Z. All game times are UTC.

## Method and conventions

- **FACT** means a value read from a source, given with its URL and pull time. **INFERENCE** means my own calculation or judgement. **UNCERTAINTY** and **OPEN** mark what is not known.
- Baseline (inference): season point differential per game (PPG minus points allowed, from ESPN) as a stand-in for net rating. I add about 2.5 points for home court. This is a generic league-wide assumption that I did not verify for this season.
- Adjustments (inference): I subtract points for **new** absences that the season numbers don't yet reflect. Absences that began weeks ago are partly reflected in recent results, so they get a smaller adjustment.
- Shrinkage: each team has played 21–23 games. Last-5 and last-10 form is weighted lightly, at about 20% at most, and the rest comes from the season baseline.
- Win probability ≈ Φ(projected margin / 12.5). The SD of 12.5 points is a common NBA rule of thumb (assumption). The intervals reflect injury and lineup uncertainty and the small sample.
- **Odds firewall:** the brief's DraftKings feed odds and the ESPN `pickcenter` field came with the data. I did **not** use them in any estimate below. Comparing my numbers to prices is Stage 2's job.
- Settlement note for basketball: moneyline, spread and totals settle on the full game including overtime.

Sources used for every event (pulled about 2026-12-05T21:30Z):
- ESPN game summary API: `https://site.api.espn.com/apis/site/v2/sports/basketball/nba/summary?event=<id>`. Provides records, injuries, last-5 results, team per-game stats, leaders and season series.
- ESPN scoreboard API: `https://site.api.espn.com/apis/site/v2/sports/basketball/nba/scoreboard?dates=20261203..20261206`. Used for rest and back-to-back checks.

---

## 1. Boston Celtics vs Detroit Pistons
Celtics at Pistons · tip-off 2026-12-06T00:30Z · Little Caesars Arena · ESPN 401909452 ([summary](https://site.api.espn.com/apis/site/v2/sports/basketball/nba/summary?event=401909452), pulled 2026-12-05 ~21:30Z)

**Facts (from the ESPN summary unless noted)**
- Records: BOS 14-8 overall (7-6 on the road, 4-6 in the last 10, won 2 straight). DET 14-7 overall (6-4 at home, 6-4 in the last 10, won 2 straight).
- Per game: BOS scores 111.0 and allows 103.0 (**+8.0**). DET scores 111.5 and allows 105.6 (**+5.9**). Both teams shoot 36% from three.
- Injuries:
  - **DET Cade Cunningham: Out** (knee). Entry dated 2026-12-04T22:19Z, expected return 2026-12-13. He is DET's leader at 24.2 PPG and 8.3 APG.
  - **DET Jalen Duren: Out** (ankle). Entry dated 2026-12-02T20:03Z.
  - **DET Taurean Prince: Out** (knee). Entry dated 2026-11-24.
  - BOS: no injuries listed.
  - FanDuel also reported Cunningham out with a knee issue on 2026-11-27 ([fanduel.com](https://www.fanduel.com/research/nba/player-news/injuries/cade-cunningham-out-november-27-2026-against-bucks-knee)). That points to a recurring knee problem.
- BOS leader: Jayson Tatum, 26.0 PPG and 6.9 APG.
- Last games: DET 12-03T00:00Z, won 97-89 vs MEM. BOS 12-03T00:30Z, won 105-99 vs CHA. Neither team played on Dec 4 or 5 ([scoreboard](https://site.api.espn.com/apis/site/v2/sports/basketball/nba/scoreboard?dates=20261205)), so both have about 3 days of rest. Neither is on a back-to-back.
- Season series: DET won 121-113 on 2026-10-20.

**Inference**
- Neutral-court gap: BOS +2.1. With DET home court, the baseline is about DET +0.4.
- Without Cunningham (primary creator) and Duren (starting center), DET drops about 5–6 points. Some of this already shows in DET's recent results, since Cunningham also missed 11-27.
- **Projected margin: BOS by about 5 (range +1 to +8).**
- **P(BOS win) ≈ 0.65 (interval 0.57–0.72). P(DET win) ≈ 0.35.**
- Total: the season baseline is about 214–217 combined. DET loses its top scorer and its last two games totaled 186 and 211. **Projected total ≈ 208 (range 201–215).**

**Forecasts handed to Stage 2**
- Primary: **Boston moneyline**, p ≈ 0.65 [0.57–0.72], confidence MODERATE.
  - Evidence: BOS has the better season differential (+8.0 vs +5.9), and DET is missing its 24.2-PPG lead guard and its starting center.
  - Limitation: the injury adjustment is an estimate. DET has stayed 6-4 over its last 10 despite the absences, and it won the October meeting.
- Alternative (runner-up): **game total Under**, with a projection near 208.
  - Evidence: DET loses its main shot creator, and both defenses allow 103–106 per game.
  - Limitation: I have no verified pace data, and I don't know what line will be posted.

**Uncertainty / open questions**
- Pace and offensive/defensive ratings were not verified (see Gaps).
- I could not find a primary-source news report for Cunningham's December status; the ESPN injury feed is the only source.
- Starting lineups and minutes have not been announced yet.

---

## 2. Memphis Grizzlies vs Portland Trail Blazers
Grizzlies at Trail Blazers · tip-off 2026-12-06T03:00Z · Moda Center · ESPN 401909453 ([summary](https://site.api.espn.com/apis/site/v2/sports/basketball/nba/summary?event=401909453), pulled 2026-12-05 ~21:30Z)

**Facts**
- Records: MEM 15-8 overall (10-3 on the road, 6-4 in the last 10, lost 3 straight). POR 15-7 overall (7-3 at home, 6-4 in the last 10).
- Per game: MEM scores 116.3 and allows 109.3 (**+7.0**). POR scores 116.0 and allows 109.6 (**+6.4**).
- POR injuries, all Out:
  - **Jrue Holiday** (shoulder): entry dated 2026-12-05T21:00Z, return 12-08.
  - **Damian Lillard** (calf): entry dated 2026-12-05T01:06Z, return 12-12.
  - **Yang Hansen** (ankle): entry dated 12-05.
  - Vit Krejci (ankle): out since 11-11.
  - Shaedon Sharpe (knee): out since 08-24, so his absence is already in the season numbers.
- MEM injuries, all Out:
  - Scotty Pippen Jr. (back): out since 11-24.
  - **Cameron Boozer** (ankle): out since 11-23. He is MEM's rebounding leader at 9.2 RPG.
  - Jerami Grant (calf): out since 11-23.
  - GG Jackson (foot): out since 11-17.
  - Richie Saunders (knee): out since 11-07.
- Leaders: POR's Deni Avdija scores 23.9 PPG and Donovan Clingan grabs 11.5 RPG. MEM's Ty Jerome scores 22.3 PPG.
- Last games: MEM 12-03T00:00Z, lost 89-97 at DET, so about 3 days of rest. POR 12-04T03:00Z, won 118-109 vs UTAH, so about 2 days of rest. Neither is on a back-to-back.
- Season series: MEM won 124-103 on 2026-10-30.

**Inference**
- Baseline: neutral MEM +0.6. With POR home court, about **POR +1.9**.
- POR has three rotation players newly out within the last day, two of them veteran guards. That is not in its season numbers, so POR drops about 3 points. I can't verify how many minutes Lillard and Holiday were playing.
- MEM's absences began around Nov 23. Only part of that is reflected in the season numbers (MEM is 2-3 since), so MEM drops about 2 points.
- **Projected margin: POR by about 1 (range −5 to +6).**
- **P(POR win) ≈ 0.53 (interval 0.42–0.63). P(MEM win) ≈ 0.47.**
- Total: the season baseline is about 225.6 combined. With guards missing on both sides, **projected total ≈ 220 (range 211–228).**

**Forecasts handed to Stage 2**
- Primary: **Portland moneyline (lean)**, p ≈ 0.53 [0.42–0.63], confidence LOW.
  - Evidence: POR has home court and a near-equal season differential, and MEM has lost 3 straight while missing several rotation players.
  - Limitation: Portland's new absences (Lillard, Holiday, Hansen) are the biggest unknown. The interval crosses 0.50, so a selection should not be forced.
- Alternative (runner-up): **game total Under the season baseline**, with a projection near 220 against a baseline of about 225.
  - Evidence: at least four likely rotation players are out across the two teams, including three guards.
  - Limitation: replacement-level lineups can play faster, and I don't know the line.

**Uncertainty / open questions**
- Web searches found no December 2026 news for Lillard or Holiday. The only source for their status is the ESPN injury feed.
- Older reporting from 2025–26 suggests Lillard's Achilles history means his 2026-27 minutes may be limited. That is not verified.
- Roster status for some 2025-26 Memphis players (for example Morant and Edey) is not listed in the feed and was not checked.

---

## 3. Los Angeles Lakers vs Oklahoma City Thunder
Lakers at Thunder · tip-off 2026-12-07T00:00Z · Paycom Center · ESPN 401937101 ([summary](https://site.api.espn.com/apis/site/v2/sports/basketball/nba/summary?event=401937101), pulled 2026-12-05 ~21:30Z)

**Facts**
- Records: LAL 17-5 overall (9-3 on the road, 7-3 in the last 10). OKC 11-11 overall (6-3 at home, **3-7 in the last 10**, lost its last game).
- Per game: LAL scores 117.4 and allows 111.6 (**+5.8**). OKC scores 112.6 and allows 110.7 (**+1.9**). OKC turns the ball over 12.3 times per game; LAL turns it over 16.3 times.
- OKC injuries:
  - Jalen Williams (leg): **Out** since 11-23, return listed 2027-03.
  - Cason Wallace (shoulder): Out since 10-31.
  - Thomas Sorber (knee): Out.
  - Jaylin Williams (back): Out since 12-01.
  - Ajay Mitchell: **Day-To-Day**, entry dated 12-03.
  - Shai Gilgeous-Alexander is **not** on the injury list. He leads OKC at 32.0 PPG.
- LAL injuries: Matisse Thybulle (ribs), Day-To-Day.
- LAL leaders: Luka Dončić scores 36.3 PPG with 7.8 APG, and Walker Kessler grabs 11.1 RPG.
- Last games: both teams played 2026-12-03T01:00Z (LAL won 129-123 at NO; OKC lost 111-119 vs BKN). Neither appears on the 12-04 or 12-05 scoreboards, so both have about 4 days of rest. Neither is on a back-to-back.
- This is the first meeting of the season.

**Inference**
- Baseline: neutral LAL +3.9. With OKC home court, about **LAL +1.4**.
- Jalen Williams's absence since 11-23 is partly in OKC's poor last 10, so I don't adjust for it again.
- OKC's 3-7 run is shrunk toward the season baseline rather than extrapolated.
- **Projected margin: LAL by about 1.5 (range −5 to +7).**
- **P(LAL win) ≈ 0.55 (interval 0.44–0.64). P(OKC win) ≈ 0.45.**
- Total: the season baseline is about 226 combined. **Projected total ≈ 224 (range 215–232).**
- Dončić points: his season average is 36.3. Shrunk toward a typical high-usage level, I project about 33–35. I did not verify per-game variance or a prop line.

**Forecasts handed to Stage 2**
- Primary: **Lakers moneyline (lean)**, p ≈ 0.55 [0.44–0.64], confidence LOW.
  - Evidence: LAL's season differential (+5.8) is much better than OKC's (+1.9), and OKC is 3-7 in its last 10 without Jalen Williams.
  - Limitation: 22 games is a small sample. My prior (not verified this season) is that OKC's 2025-26 track record makes its true strength higher than its current +1.9 shows.
- Alternative (runner-up): **Luka Dončić points Over**, only if the line is set clearly below his ~33–35 projection.
  - Evidence: he leads the league-level scoring in this data at 36.3 PPG on high usage.
  - Limitation: I didn't see the prop line, game-log variance or minutes, and Stage 2 must verify that the market exists.

**Uncertainty / open questions**
- OKC's true strength is a regression question: is it closer to its prior-season level or to this year's 11-11? This is the largest model risk across all three events.
- Ajay Mitchell's and Thybulle's statuses won't be known until injury reports near tip-off.

---

## Cross-event notes (inference)
- **Strongest to weakest statistical case:** Event 1 (BOS, MODERATE), then Event 3 (LAL lean, LOW), then Event 2 (POR lean, LOW).
- **Correlation:** the three games are independent, with no shared teams. However, the Event 1 and Event 2 Under forecasts both rest on the same injury-driven logic, so they share model error.
- **Not checked:** I did not compare any of this to prices, so nothing here is a value claim.

## Agent
- **Role:** Statistics specialist (Stage 1 of 3). This was the only role that ran in this session. No market specialist or final reviewer ran here, and no sub-agents were spawned.
- **Model:** Claude Opus 5.5 (`claude-opus-5-5`), single agent.
- **Tools used:**
  - ESPN public JSON APIs (summary and scoreboard).
  - Two web searches. One found FanDuel's 2026-11-27 Cunningham note. The other returned only older 2025–Feb 2026 Grizzlies/Blazers injury pages, which I did not use as current facts.
  - A Basketball-Reference fetch failed (blocked or redirected).
- **Gaps:**
  - **Pace and offensive/defensive ratings were not verified.** ESPN's team statistics endpoint returned nothing, and Basketball-Reference was blocked. I used point differential as a stand-in.
  - Usage rates and rotation minutes were not retrieved.
  - Injury statuses come from the ESPN feed only and are not corroborated by official NBA injury reports.
  - The home-court value (+2.5) and margin SD (12.5) are generic assumptions.
  - Indoor sport, so weather does not apply.
  - No odds were used in any estimate. All prices are "not observed" by this stage.
