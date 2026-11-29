# Job Scanner: Requirements

Last updated 19 Oct 2026. Kept in the repo and updated with each change.

**Build status:** All four phases are built: the rule filter, CV upload, chunking, keyword and embedding scores, the scoring run log, the Score column, filter and sort, and Phase 4 (Fit rating, `jobscan eval` and the Eval page). Calibrating the weights and bands from your own ratings is the step that remains, and it needs your data. Not yet checked against the live Gemini service (the build sandbox cannot reach Google), so the first real run is the test of the request format and the quota counting.

## Purpose and scope

A personal, local-first LinkedIn job scanner and tracker for a Technical Program Manager job search in Bengaluru. The new goal is to rank roles by how well they fit the CV, at zero cost.

- Runs on one Mac: Python, SQLite, Flask. Scans are started from the terminal.
- For personal use only, not hosted for others.
- Nothing is silently deleted or hidden. Every filter leaves the role visible with a reason.
- Everything new must be free to run.

## Already built

- **Scan:** LinkedIn guest search with paced, throttle-aware requests. 13 default title phrases, editable on the Config page. Time window is configurable (default last 24 hours).
- **Tracking:** 9 statuses in workflow order: Not Applied, Not relevant, Closed, Skipped, Applied, Initial screening rejected, Interview phase rejected, Interview Ongoing, Interview cleared. Dropdowns and filters list them A to Z.
- **Side panel:** clicking a role opens a panel instead of a new page. Up/down arrows and Esc work. Status changes save in the background and the scroll position is kept.
- **Summary tab:** a pivot with one row per fetch date, a Fetched count and every status as a column. Only the cells are clickable.
- **Job descriptions:** fetched for new roles (one request per role, 8 to 12 seconds apart). Shown in the panel with seniority, employment type, industries and job function, and included in search. Config: per-run cap (default 60, 0 turns it off) and recent-roles window. A failed fetch is retried up to 3 times and never fails a scan.
- **Rule filter (Phase 1):** see the next section.
- **README:** problem statement, objectives, current status, how to use.
- **Known limitation:** the same job can show twice when the location text differs, for example "Pune District" and "Pune/Pimpri-Chinchwad Area". Fix deferred.

## CV upload and rule filter

**CV (built)**

- Upload the CV (PDF, DOCX or text) on the CV page. The extracted text is stored locally. Limits: 5 MB, 20 PDF pages, 100,000 characters.
- Replacing the CV marks every score stale. Stale scores are recomputed by `jobscan score` or at the next scan, cheaply, because the role vectors are cached. Re-uploading the same text changes nothing.
- The CV page shows how the CV was split, so missing content is visible. The name and contact lines are dropped before anything is sent.

**Rule filter (built).** Runs before scoring. Every value is a setting in the "Fit filters" group on the Config page and applies at once.

| Rule | Behaviour | Default |
| --- | --- | --- |
| Recency | Skip roles fetched more than X days ago (fetched date, not posted date) | 1 day |
| Years of experience | Skip when the role asks for fewer years than the minimum. The highest minimum named in the description counts. No stated years means keep | 3 years |
| Seniority | Skip intern, junior and trainee in the title, and LinkedIn levels Internship and Entry level. "Associate" counts as junior unless followed by director, VP, vice, principal, partner or head | Editable word and level lists |
| Excluded companies | Case-insensitive whole words, so "Amazon" also catches "Amazon Development Centre" but not "Amazonian Foods" | Amazon, Intuit |
| Already actioned | Skip roles with these statuses | Applied, Closed, Skipped, Not relevant |
| Deny keywords | Matched on the title only, as whole words or phrases, never the description | sales, warehouse, SAP functional |
| Excluded industries | LinkedIn's own Industries line for the role, matched by whole name, any case (for example Staffing and Recruiting, Construction). Only roles whose description has been fetched have one | None (you choose) |

**What a filtered role looks like:** it stays in the list, unscored, with a grey tag such as "Excluded: company". Hover shows the full reason. A "+2" means two more reasons. The side panel lists them all. The Roles page has an Any fit, Eligible and Excluded filter, and the CSV export follows it.

## Scoring pipeline (Phases 2 and 3)

Roles that pass the rule filter get one fit score from 0 to 100, built from a keyword score and a meaning score.

1. **Prepare text (built).** Descriptions are split by heading into requirement, responsibility, company and other parts, then bullets are packed into chunks of about 40 words (setting; 100 at most, and fragments under 6 words are merged). Packing replaced one chunk per bullet because real descriptions have about 13 chunks that way against about 25 one per bullet, which would halve the daily quota. Without clear headings every chunk gets weight 1. CV chunks are one per achievement bullet with employer and title in front, plus paragraphs and unused sections such as education (36 on the real CV).
2. **Keyword score (built, a deviation).** The plan was the `rank-bm25` library. BM25 ranks documents against a query, but here the CV is a single document and the roles are the queries, so it does not fit. Instead: each role term is weighted by IDF over all stored descriptions and by its chunk's section weight, then coverage = the weighted share of the role's important terms that appear in the CV, with BM25-style saturation (k1 1.2). Terms are lowercased, stemmed lightly and stripped of stop words and digits. Local, no library, no API.
3. **Embeddings (built).** Gemini `gemini-embedding-001` via REST, key from `GEMINI_API_KEY`, 768 dimensions (truncated and re-normalised in our code), task type SEMANTIC_SIMILARITY. Texts are sent in batches of 20 and cached by text hash and model, so an unchanged text is never sent twice.
4. **Cosine similarity (built).** For each role chunk, the closest CV chunk (top K, default 1), averaged with section weights: requirement 2, responsibility 1, company 0 (settings). Company chunks are not embedded.
5. **Merge (built).** Each raw score is mapped to 0 to 100 between a floor and a ceiling (keyword 0.08 to 0.20, meaning 0.50 to 0.85), then combined: 40% keyword, 60% meaning. Bands: Strong 70 or more, Partial 50 to 69, Weak below 50. All of these are settings.
6. **LLM review (not planned for now).** Left out of the first release. Revisit if the eval shows costly misses, such as ops roles scoring high.

**Storage (built).** All in SQLite, no vector database. Only the raw keyword and meaning values are stored per role, with a fingerprint of everything that produced them (chunker version, CV, model and dimensions, chunk weights, top K, chunk size, description). Weights, floors, ceilings and bands are applied when read, so changing them takes effect at once with no re-scoring. A fingerprint mismatch shows the score as Stale. Vectors are float32 BLOBs keyed by text hash and `model@dimensions`, so vectors from different models are never compared.

**Limits (built).** A sliding-window limiter keeps to 90 texts and 25,000 tokens a minute. The daily limit (1,000 texts, counted over a rolling 24 hours from the run log) stops a run cleanly as partial. Rate-limit and temporary errors are retried up to 4 times with growing waits. A bad key stops the run at once. Roles not reached are scored on the next run. Measured on the real database with a stand-in embedder: 21 eligible roles took 283 texts in 19 requests.

**Reading the score.** It is a relative rank, not a percentage of fit. A role scoring 78 looks closer to the CV than one scoring 60. The floors, ceilings, weights and bands are guesses until calibrated by marking about 20 roles as good or bad (Phase 4).

## When scoring runs

- **Automatic (built):** at the end of every scan, after descriptions are fetched, unless `score_after_scan` is 0. It scores roles that pass the rule filter and have a description, plus any whose score is stale. With no CV it prints "Scoring skipped".
- **Terminal (built):** `jobscan score` does the same on demand, for example after a CV change. Re-scoring after a CV change is deliberately done here, not by the web app, so a long run is never tied to a browser request.
- **On demand (built):** a Score / Re-score button in the side panel. It works on any role, including excluded ones.
- **No description yet:** the role shows no score until one is fetched.
- A scoring failure never fails a scan, and Ctrl-C during scoring exits 130 and marks the run failed.

## Scoring run log and visibility

Every scoring run (automatic, button or re-score) is recorded and shown in the app.

- **Where (built):** a "Scoring" block on the Summary page, a table of the last 10 runs, and the summary lines at the end of the scan or `score` output.
- **Headline:** last scored time, trigger, and duration.
- **Counts per run:**
    - roles considered
    - excluded by rule, split by reason (recency, years, seniority, company, status, title keyword)
    - unscored because no description yet
    - scored, split into strong, partial and weak fit (bands from calibration)
    - failed or throttled
- **Usage:** chunks embedded, requests made, tokens used (taken from the API if returned, otherwise estimated), and the share of the daily request limit used.
- Token counts are marked estimated (characters divided by 3) unless the API reported them.
- Scores are saved wave by wave, so an interrupted run keeps what it finished.

## Labels and evals (Phase 4, built)

**Labels**

- A role is Good or Bad only when you rate it yourself: 👍 Good or 👎 Poor in the side panel. Clear removes the rating.
- A status never makes a role Good or Bad.
- A rated role shows a thumb next to its title. The panel says "Counts in the eval" or "Not in the eval".
- The rating is stored on the role (schema version 8).

**Eval (`jobscan eval` and the Eval page)**

- It checks whether the fit score ranks your Good roles above your Poor roles. Only rated roles count, and only those with a score can be tested.
- `jobscan eval` scores the rated roles that have a description but no current score, then prints the report.
- The Eval page shows the same report. It never scores anything itself.
- `jobscan details` fetches missing descriptions for recent roles, the same ones a scan covers (the last 3 days by default), for example after a throttle. Older roles are not fetched.
- The order is: descriptions, then scores, then ratings.
- The report shows:
    - a funnel: roles with a current score (Strong, Partial, Weak), then those that are also rated (good, bad)
    - for keywords only, meaning only and the current mix: AUC, the average score of good roles, the average score of bad roles, and how many good roles are in the top 10
    - AUC at every 10% keyword share, and the best share
    - the cut-off score that keeps the most good roles and lets through the fewest bad ones
    - the good roles scored lowest and the bad roles scored highest
    - "Directional only" until there are at least 5 good, 5 bad and 20 scored roles
- The eval never changes settings. It only shows what to change and where.

**Cutting irrelevant roles**

- **Search phrase yield:** per search phrase, how many rated roles were good and bad, so an over-broad phrase shows up.
- **Deny word ideas:** title words in at least 2 bad roles and no good one, not already denied, and not part of a search phrase. One click adds the word to the title deny words.
- **Industry ideas:** LinkedIn industries on at least 2 bad roles and no good one. One click adds the industry to Excluded industries.
- Both only tag roles Excluded. Nothing is hidden or deleted, and each can be removed on the Config page.

## Display, config, privacy, errors

- **Roles list (built):** a Fit column (Eligible or the exclusion tag) and a Score column with a band pill. Filters: Any score, Strong, Partial, Weak, Unscored. Sort: Best fit first (unscored last). The CSV export follows both and adds Fit Score and Fit Band.
- **Advanced filters (built):** the Roles page keeps search, status and possible duplicates in the main bar. Fit, Score and the sort (Newest first or Best fit first) sit in a collapsible Advanced filters section. It opens by itself, with an "on" badge, whenever one of them is active.
- **Side panel (built):** the Fit filter result with reasons, the score with its parts, a Score / Re-score button, and the Good fit / Poor fit rating.
- **Eval page (built):** a nav tab with the report above.
- **Config (built):** the Fit filters group, an Excluded industries setting in the Fit filters group, a Scoring group (weights, floors, ceilings, bands, chunking) and an Embeddings (Gemini) group (model, dimensions, batch size, rate and daily limits). Invalid pairs such as floor above ceiling are rejected.
- **API key:** an environment variable or an untracked local file. Never in the database or git.
- **Privacy:** the CV and descriptions go to Google's free tier. Accepted for now. Google's pricing page says free-tier content is used to improve its products for most models, and this is not confirmed for embeddings.
- **Rate limits and failures:** small batches, back off when throttled, retry on the next scan. A scoring failure never fails a scan.
- **Cost:** zero.

## Deferred items, open questions, build order

**Deferred**

- Duplicate-location fix (declined for now).
- Tech versus ops filter for "Program Manager" titles. Open: auto-mark ops titles "Not relevant" or only tag them. Fit scoring may cover most of this.
- Work type (remote, hybrid, on-site): not in the posting page.
- Hosting for others: advised against because of LinkedIn data.
- Git commit and push: commands given, to be run by Nikhil.

**Open questions**

- LLM review: done as Round 15 (AI fit scoring, built).
- Whether a batched embedding request counts as one request or one per text against the Gemini quota (100 per minute, 30K tokens per minute, 1K per day) is not verified. The build assumes the worse case, one per text, so it can only under-use the quota. Check the AI Studio usage meter after the first real run. The batch request body and response shape were written from the API reference and are also unverified.
- Score weights and bands: calibrate on about 20 rated roles, using the Eval page.
- Fit score weights and ranges: to be discussed again. Open points:
    - How the 40:60 keyword to meaning weights were chosen, and why each signal has its own floor and ceiling (keyword 0.08 to 0.20, meaning 0.50 to 0.85).
    - How your Good and Poor ratings can validate the weights, the ranges and the bands (AUC by keyword share, the best cut-off score, the lowest-scored Good roles).
    - Whether to keep the fixed ranges or replace them with percentile ranks.
    - Nothing is changed until this is agreed.
    - Not needed if Round 15 (AI fit scoring) is agreed, since weights and ranges go away.

**Build order**

1. Rule filter, Config group and exclusion tags. **Built.**
2. CV upload, chunking and keyword score. **Built.**
3. Gemini embeddings, cosine, merge and the scoring run log. **Built.**
4. Fit rating, `jobscan eval`, `jobscan details`, the Eval page and the relevance tools. **Built.** Calibrating the weights and bands needs about 20 or more rated roles.
5. AI fit scoring: see Round 15 (built).

## Round 5: scheduled scan and panel changes (built)

Agreed on 22 Oct 2026 and built the same day. Not yet checked on a real Mac: the launchd, Keychain and notification steps were tested against stand-ins, because the build sandbox is Linux. The README is not changed, and from now on it is only changed after the user has reviewed the proposed text.

### A. Scheduled daily scan (opt-in, built)

This reverses the earlier "no schedule" goal, so it stays off until switched on.

- **Where it runs:** on the user's Mac, not in the cloud. The database, CV and browser session are local, and a cloud IP is more likely to be blocked. A macOS `launchd` job runs `jobscan scan` once a day, at a time the user sets (for example 8am). The scan already scores new roles at the end.
- **Commands:** `jobscan schedule on` and `jobscan schedule off` write and remove the job. `jobscan status` shows the schedule state.
- **Missed runs:** `launchd` runs a job missed during sleep when the Mac wakes. It does not run a job missed while the Mac was off, so the job also runs at login, and skips the run if a scan already completed that day.
- **Search window (configurable):** the scheduled scan does not default to the last 24 hours. It uses a Config value for how far back to look (the existing `time_window_seconds`, sent to LinkedIn as `f_TPR=r<seconds>`), so a skipped day can be covered by widening it. Two cautions: only 86400 seconds has been confirmed against LinkedIn, and the scan prints a warning at the start for any other value, so a wider value must be tested on the first run. The scan already warns when the last successful run is older than the window, which is how a gap is flagged. `fit_recency_days` (default 1) also drops roles older than that from scoring, so it must be raised to match, or older roles found by a wider scan are excluded. The wider the window, the more roles and texts each run uses, against the 1,000 daily limit.
- **AI key:** the job reads it from the macOS Keychain at run time (item `jobscan-ai`, passed to the scan as the variable named in Config, default `MISTRAL_API_KEY`). With Legacy scoring on it reads the old item `jobscan-gemini` as `GEMINI_API_KEY`. It is never written to a file, a log, the job definition or a URL.
- **Absolute paths:** the job uses absolute paths to Python and the project, because it has no shell setup.
- **Time limit:** a wrapper stops the scan after a set time (default 180 minutes, since scans have taken up to about 2.5 hours), so a hang cannot block the next day, and sends a notification.
- **Overlap:** the existing `scan.lock` file refuses a second scan while one runs, so a scheduled run and a manual run cannot overlap.
- **Throttling:** unchanged. Listing pages retry `retry_count` times (3) and abort after `abort_after_consecutive_throttles` (5) consecutive throttles. Description fetching stops after 2 throttles and the roles are retried on the next run. No claim is made that a schedule is throttled less than manual use.
- **Notifications:** a macOS notification on failure or timeout. An optional setting, off by default, adds one when a scan ends, for example "6 new roles, 2 Strong".
- **Logs:** each run writes a log file with no secrets in it.
- **Status of a running job:** a run is recorded as `running` from its start, so `jobscan status` shows "Latest run: #N running". Live progress, such as keywords done and roles found so far, is not stored yet. The plan is to update the run record as the scan advances and show it in `jobscan status` and on the Summary page, with start time, elapsed time and the last result.
- **Not included:** Naukri. Its terms prohibit scraping and it uses bot detection. If wanted later, the first option to check is parsing Naukri's job alert emails.

**How it works as built**

- **Commands:** `jobscan schedule on`, `schedule off` and `schedule status`. `jobscan scheduled-run` is what the job calls. `jobscan status` and the Summary page show the schedule state.
- **Config group "Scheduled scan":** run time (HH:MM, IST), stop-after minutes (default 180) and notify-when-a-scan-ends (0 or 1). Changing the time needs `jobscan schedule on` again, because launchd holds the time.
- **Keychain:** store the key once with `security add-generic-password -a "$USER" -s jobscan-ai -w`, which asks for the key so it is not typed on the command line. `schedule on` prints this if the key is missing.
- **Skip rule:** the run is skipped when a scan that ended well (success or partial) started today. A failed scan does not block the next attempt.
- **Time limit:** at the limit the scan gets Ctrl-C, so it can close its run record. If it is still running 60 seconds later it is killed.
- **Notifications:** failure, timeout, a partial run, a missing key and an invalid config always notify. Success notifies only if the setting is 1, and says how many new roles and how many are Strong. A scan that declines to start (another running, or the minimum gap) is silent.
- **Running status:** no new storage. A run is saved as running at its start and each keyword's result is saved as it finishes, so `jobscan status` and the Summary page show keywords done, new roles so far and elapsed time. The Summary page needs a refresh to update.
- **Window note:** `schedule on` prints a note when Fit recency is shorter than the scan window.
- **Panel changes (B):** the Link row reads "Open on LinkedIn" (the address is in the tooltip). Status and Applied On share a row. The eval note under Your rating is one short line. The comments box grows as the user types, up to a limit.

### B. Side panel: less scrolling (built)

- Posted date: remove the "(LinkedIn said ...)" text from the column. It stays in the tooltip.
- Fit filter: show all exclusion reasons on one line as short tags, wrapping only when there is no room.
- Score this role: move it onto the same row as the Fit score.
- Your rating: fit in one or two lines (Good and Bad buttons and a short label).
- Role description: a smaller default height, since it has its own scroll.
- Comments: a shorter box that grows as the user types.
- Aim: remove or reduce the panel scroll without removing needed content. The full description stays reachable.

### C. Config page (built in the last build)

- "Texts per request" is no longer a setting. It is fixed at 20.
- The Title phrases table has no Remove column. Clearing the text deletes a phrase. The Phrase boxes are wider.
- The hints for "Texts per minute" and "Texts per 24 hours" say Google counts each text as one request. A dashboard check showed about 400 requests for 364 texts, so the app counts texts.

### D. Settled answers

- Chunk size stays at 40 words. 100 words would halve the texts but blur each chunk's meaning, mismatch the short CV chunks, compress scores, and force a re-embed. 60 is the safer step if quota ever matters.
- Raising texts per request does not reduce usage, because Google counts each text separately.
- A text is one chunk of a description or CV (about 290 characters, 39 words), not a word. A role averages about 11 to 13 chunks, and the cap is 40.

## Q&A

**Is "reduce to 768 numbers" quantization?**

- No. It is dimension reduction: keep the first 768 of the 3072 numbers.
- Quality barely drops. Google's benchmark for `gemini-embedding-001` shows 67.99 at 768 against 68.16 at 2048.
- With `-001`, our code re-normalises the shorter vector before comparing.

**When does scoring run?**

- Automatically after every scan, for new roles that pass the rule filter.
- On demand with the "Score this role" button.
- Roles with no description stay unscored until one is fetched.

**How is the meaning score calculated?**

- Split the role and the CV into pieces. For each role piece, find the closest CV piece. Average these best matches, counting requirements twice, responsibilities once and company text not at all.
- Example, with made-up numbers:

| Role piece | Type | Closest CV piece | Similarity | Weight |
| --- | --- | --- | --- | --- |
| Own delivery of payment gateway integrations | Requirement | Led PSP integrations at Swiggy | 0.82 | 2 |
| Manage stakeholders across engineering teams | Requirement | Cross-functional delivery with 5 teams | 0.78 | 2 |
| Drive cloud migration programs | Responsibility | Cloud cost optimization program | 0.60 | 1 |
| We are a fast-growing fintech | About the company | Nothing close | 0.30 | 0 |

- Weighted average: (0.82 x 2 + 0.78 x 2 + 0.60 x 1) / 5 = 0.76. The company line has weight 0, so it is ignored.
- That raw value is mapped to 0 to 100 using the calibration, and then merged with the keyword score.

**Will semantic search already separate ops roles from tech roles?**

- Mostly for domain. A supply chain ops role usually sits further from a payments or software CV than a tech program role does.
- It is weaker on borderline roles, on numbers such as years, and on negations.
- Years: the rule filter handles the minimum. Nothing handles "too senior" yet.
- The eval will show whether ops roles still score high.

**Why no LLM review for now?**

- Keyword score and embeddings give a score only, with no reasons.
- An LLM could add reasons and catch ops, seniority and years mismatches.
- It is left out of the first release. Revisit if the eval shows costly misses.

**How are roles marked good or bad?**

- From statuses: Applied and interview statuses are good, Not relevant is bad.
- From a thumbs up/down Fit rating on every role, which overrides the status.

**What are the default weights, and can they be changed?**

- 40% keyword, 60% embeddings. Chunk weights: requirement 2, responsibility 1, company 0.
- All are settings. They are starting guesses, tuned with the eval.

**Why show filtered roles instead of hiding them?**

- Nothing is lost, and the grey tag tells you why a role was skipped.

**Is a vector database needed?**

- No. At hundreds to a few thousand roles, vectors sit in SQLite and cosine runs in Python.

**What leaves the machine?**

- The CV text and role descriptions are sent to Google to create embeddings.
- Rule filter, keyword score, cosine and scoring run locally.

**What is the Gemini free-tier quota?**

- Checked in AI Studio for Gemini Embedding 1: 100 requests per minute, 30,000 tokens per minute, 1,000 requests per day.
- The code is built for low limits: small batches, backoff, retry on the next scan.

**How are descriptions chunked, and how many chunks can a role have?**

- The description is split by section heading: requirement ("Requirements", "Qualifications"), responsibility ("What you'll do") or company ("About us", "Benefits").
- Each section is cut into chunks of about 100 words or fewer, one bullet or short paragraph each. A long section gives several chunks.
- Every chunk keeps its section's weight: requirement 2, responsibility 1, company 0.
- A role can have many chunks, for example 3 requirement, 5 responsibility and 2 company. A cap per role bounds the number of API calls.
- Company chunks are not embedded at all, which saves API calls.
- No clear headings means every chunk gets weight 1.

**Why do requirement chunks get 2x?**

- Requirements are what the employer screens on, so a match there matters most.
- 2, 1 and 0 are starting guesses, not derived numbers. They are settings and the eval can tune them.

**Will the score rise if a role chunk matches several CV chunks?**

- No. Only the best CV match per role chunk counts. One strong match answers "is this need covered?".
- This stops a CV that repeats a topic in many bullets from beating one that says it once.
- "Matches per chunk" (k) is a setting, default 1. The eval compares k = 1 against 2 or 3.

**How long does scoring take for about 50 new roles?**

- Estimate, not measured: about 4 to 8 minutes. About 750 chunks is roughly 100K tokens, and the 30K tokens-per-minute limit sets the floor at about 4 minutes.
- Keyword score and cosine take milliseconds. Almost all the time is waiting on the API.
- Descriptions are fetched first (8 to 12 seconds per role), then scoring runs.
- To be measured after the build.

**Does scoring start automatically, and can I use the app meanwhile?**

- Yes, it starts at the end of each scan, after descriptions are fetched.
- The scan and scoring run in the terminal, separate from the web app, so the app stays usable.
- Scores are saved in small batches, so they appear as they finish.
- The "Score this role" button runs inside the web app for about 1 to 3 seconds. The app handles one request at a time, so other clicks wait briefly.

**How will I see when scoring last ran, and its numbers?**

- A "Scoring" block on the Summary page, a run history table, and a line at the end of the scan output.
- It shows last run time, roles considered, excluded by reason, scored, strong, partial and weak counts, failures, chunks embedded, tokens used and share of the daily limit.

**Where does this document live?**

- In the repo as docs/REQUIREMENTS.md, updated with each code change.

**What did the real data show?**

- 23 of 123 roles in the first database copy had descriptions, from 174 to 1,424 words, median about 550.
- Section headings vary a lot ("Key responsibilities", "Minimum qualifications", "What we look for"), so heading detection needs a wide list and a fallback.
- Years appear in many shapes ("1-5 years", "5 to 10 years", "8+ years", "Minimum 5 years"). The highest minimum named is used, so a role is only excluded when every figure is low.

## Roles list paging (built)
- Shows 20 roles per page by default.
- "Rows per page" offers 20, 50 or 100. Changing it returns to page 1.
- The choice is remembered in the browser (cookie).
- Previous and Next links appear above and below the table. Filters carry over.

## Roles list sorting (built)
- Click a column header to sort: Title, Company, Location, Posted, Fetched, Fit, Score, Status, Applied.
- First click: A to Z for text, newest or highest first for dates and Score. A second click flips it. An arrow marks the active column.
- Sorting covers the whole filtered list, not only the rows on the page. Paging and filters carry the sort.
- Empty values always go last. Equal values keep newest-fetched first.
- Default is Fetched, newest first. The "Best fit first" dropdown is gone; click Score instead.
- Export CSV follows the same sort.

## Minimum salary filter (built)
- Config, Fit filters: "Minimum salary (INR per year)", default 10 lakh. 0 turns it off.
- The salary is read from the stored job description. Nothing is added to the scan.
- It reads amounts like "6-9 LPA", "8 to 12 lakh", "Rs 6,00,000 per year", "INR 50,000 per month".
- A bare amount with no unit or period is ignored, as are other currencies and hourly pay.
- The lower end of the range is compared with the minimum. Below it, the role shows "Excluded: salary".
- If several salaries appear, the highest lower end is used, so a stray small figure cannot exclude a role.
- A role with no salary found stays eligible.
- `jobscan salary-check` shows how many stored descriptions list a salary, how many fall below the minimum, and some examples.

## Description throttling (built)
- Job descriptions use the same two Config settings as the listing pages: "Retries per page or description" and "Abort after throttled responses in a row". The retry wait is shared too.
- A throttled description is retried after the retry wait, up to the retry limit. If it is still throttled, it is left for the next run and does not count as a failure.
- Any success resets the count. The description step stops once the abort limit is reached in a row. The scan itself is not affected.

## Descriptions pending (built)
- `jobscan status` and the Summary page show "Descriptions pending: N".
- N counts roles without a description from the last few days (Config "detail_max_age_days", 3 by default), the same ones `jobscan details` fetches. Roles it gave up on are not counted.

## Summary page now holds the run log (built)
- The Run Log tab is gone. The Summary page has four parts, top to bottom: roles by day, Scans, run details, Scoring.
- Scans is the old run table. It shows the last 10 runs, with a "Show more runs" link for 30 and "Show fewer runs" to go back.
- Click a run number to see its details. They sit in a collapsed "Details of run #N" section, like Advanced filters, and open when you choose a run. By default they are for the latest run.
- The details are the same as before: by keyword, match rate by page depth, matches by phrase, skipped titles.
- Old `/runs` links redirect to the Summary page.

## Skipped titles section (built)
- Skipped titles are no longer part of "Details of run #N". The run details keep the status line, note, by keyword, match rate by page depth and matches by phrase.
- A separate collapsed section "Skipped titles, last 7 days (N)" lists titles that matched no phrase, across all scans, each role once, newest first.
- It shows 10 rows. "Show more" opens up to 200, and "Show fewer" goes back.
- The number of days follows Config "skipped_titles_retention_days" (7 by default).

## Export of rated roles (built)
- The Eval tab has "Export rated roles (CSV)". It appears once at least one role is rated.
- One row per role you rated. Columns: title, company, location, matched phrase, your rating, comments, status, final score and band, keyword and meaning scores (0 to 100 and raw), fit filter result, level, employment type, job function, industries, description.
- Contact names, application dates, links and the CV are left out.
- A score is blank when it is out of date or the role has not been scored.
- It is meant for working out why the score gets some roles wrong.

## Fit refreshes after a status change (built)
- Changing a role's status from the Roles table or the side panel now updates its Fit cell, and the Fit line in the panel, straight away. Before, they showed the old result until the page was reloaded.

## Round 6: follow-ups and multi-select filters (built)

### Follow-up tracking
- Each role gets a "Follow-up needed" checkbox and a "Next follow-up" date. The date stays blank until you set it.
- Each role also keeps contact details: name (the existing Contact person field), email, phone and LinkedIn URL. All are optional.
- Notes about a follow-up go in the existing Comments field.
- In the side panel, the follow-up row sits under Status and Applied On. The contact block sits above Comments.
- Email and LinkedIn show as links once filled. The LinkedIn link must be a linkedin.com address.
- A role with the box ticked has one follow-up state:
  - Due: the date is today.
  - Upcoming: the date is after today.
  - Overdue: the date is before today. It shows in red.
  - No date set: the box is ticked and the date is blank.
- The Roles table shows the state as a tag in the Title cell, for example "Follow-up: Overdue (24 Oct)". There is no new column.
- If the box is not ticked, the date is kept but ignored.
- Export CSV includes the new fields.

### Multi-select filters
- Status, Fit, Score, Follow-up and Fetched date are tick-box dropdowns. You can tick one or more values.
- Nothing ticked means All. So the "Any ..." entries, "Scored only" and "All follow-ups" are removed.
- Fetched date lists the last 14 days, newest first, with a count for each. Nothing ticked means every date, including older ones.
- Follow-up filter values: Due, Upcoming, Overdue, No date set.
- When Due, Upcoming or Overdue is ticked, the list sorts by the earliest follow-up date.
- Paging, sorting, Export CSV and the Summary page links keep working with several values.

## Round 7: Naukri semi-automatic run (built; the live browser part is not yet tested against Naukri)

### How it gets the data
- Naukri has no public API. Its own search and job calls (`jobapi/v3/search`, `jobapi/v4/job/<id>`) refuse plain requests: a direct call returns "recaptcha required" (HTTP 406), and from the address bar a 400 asking for App Id and SystemId headers.
- So the run uses a real, visible Chrome window. It loads Naukri pages the way you would, and reads the JSON that the page itself receives from those calls. It does not call the API directly and it reads no page layout.
- It never solves or avoids a captcha. If one appears, the run pauses and waits while you solve it in the window, then carries on.
- The session is logged out. Every run opens a fresh private window (like an incognito window): no sign-in, no saved cookies, nothing kept afterwards. It is separate from your normal Chrome.
- The browser package is an optional install. LinkedIn-only use is unchanged.

### When it runs
- Manual only, with `jobscan naukri`. No daily schedule, because it needs the visible window and you at the Mac.
- Reminder: when the last Naukri run is more than 2 days old, a line shows at the top of the Roles page and in `jobscan status`, for example "Naukri last run: 3 days ago. Run jobscan naukri." Nothing shows otherwise. It is passive: no notification or email.
- First run covers the last 24 hours only.

### What it does
1. Searches Naukri for India with the existing title-phrase keywords, one results page at a time. It moves to the next page by opening that page's own address (the same as clicking Next), with a delay between pages.
2. Keeps roles posted in the run window and applies the existing title rules and Fit filters.
3. For roles that pass, opens the job's own page to read the full description. The search list gives only a short snippet for most roles when logged out.
4. Saves each role with Portal = Naukri, keyed by Naukri job ID, so a role is never saved twice.
5. Marks a role Closed when its job page says it is closed or expired.
6. Scoring then runs as it does after a LinkedIn scan.

### Data kept per role
- From the search list: job ID, title, company, link, location, experience range, salary (when shown), posted time, skills.
- From the job page: full description, exact posted time, industry, job role, functional area, employment type.
- Salary is shown on only about 15 to 20 percent of roles. Roles without it stay in, as for LinkedIn.
- Experience range (minimum and maximum years) is saved as numbers. This allows a maximum-years Fit rule later, which is not part of this round.
- Company rating and review count, vacancies, and apply and view counts are not stored in this round.

### Duplicates
- A Naukri role with the same company, title and city as an existing role from either portal is flagged "Possible duplicate". Nothing is hidden.

### Limits and failures
- Pages per run are capped (default 5). A job-page visit is also paced.
- The run stops after repeated captchas, or when the page data is not in the expected shape. It then fails with a clear message and saves nothing from the broken page.
- "tpm" also matches unrelated roles (for example Total Productive Maintenance). The existing title phrases and Fit rules filter these out, so many roles will be skipped.

### Changes by tab
- **Roles:** a Portal column, with the first three columns narrowed so there is no horizontal scroll. A Portal tick-box filter sits before the search box. Existing LinkedIn data is not affected, since roles are already keyed by portal and job ID.
- **Summary:**
  - The first two tables get a Portal selector (All, LinkedIn, Naukri) in place of extra columns, to avoid horizontal scroll.
  - Column headings wrap after a set length and show the full name on hover.
  - The latest run for each portal is shown side by side. Older runs stay under "show more".
  - The Skipped titles table gets a Portal column.
- **Scoring:** the Trigger column says what started the scoring, for example "After LinkedIn scan" or "After Naukri run". Naukri roles share the same daily embedding quota.
- **Config:** a Naukri section with pages per run, delay between pages, location (default India), the cap on job-page visits, the maximum age of roles to fetch, and the number of captchas before stopping. Keywords reuse the current title phrases. Fit filters and Scoring stay shared.
- **Eval:** stays combined, with a Portal filter.

### Built notes
- Start with `pip install playwright` (the `jobscan[naukri]` extra only works after `pip install -e .` is re-run). It drives the Chrome already on the Mac, so there is no separate browser download.
- Run with `jobscan naukri`. `jobscan status` shows the latest Naukri run and the reminder.
- Experience and salary from Naukri are written as two plain lines at the top of the saved description, so the existing Fit rules (minimum years, minimum salary) read them.
- A list description of 1,500 characters or more is taken as the full text and saves a job-page visit. Shorter ones are treated as snippets.
- The page-data check: if a search reply does not have the expected shape, the run stops as "Naukri data layout changed" and saves nothing from it.
- Closed detection only trusts clear signals (page not found, or an "expired" notice in the data). Naukri's real closed-job reply has not been seen yet, so it may need adjusting.
- Scoring after a Naukri run is labelled "After Naukri run". Older scoring runs keep "After a scan".
- Descriptions pending, the Roles header's last successful run, the minimum gap between runs and the daily schedule still refer to LinkedIn only.

### Still to check on the real site
- That a fresh private window gets Naukri's search data without a captcha on every page.
- That the next-page addresses (`<keyword>-jobs-in-<place>-2`) work as built.
- That the in-page fallback request, which sends the same app id header the site uses, is accepted if the page does not load the data itself.
- Compare the same search logged in and logged out (first 20 job IDs, description length) to confirm logged out loses nothing that matters.

## Round 8: Config sections and Naukri paging

### Config page (built)
- Three sections: **Common**, **LinkedIn**, **Naukri**. Every setting is in exactly one. A setting used by both portals is in Common, so no extra label is needed.
- **Common:** title phrases, title match mode, stop after empty pages, descriptions window (days), Fit filters, Scoring, Embeddings, keep skipped titles (days).
- **LinkedIn:** location, geo ID, posted within, page cap, pacing, throttling, descriptions per scan, minimum gap between runs, scheduled scan.
- **Naukri:** the Naukri settings from Round 7.

### Naukri paging (built; needs a live check)
- Page 1 is opened in the window. Pages 2 and on are asked for through the same search call the page made, with only the page number changed. The next-page address did not give different results.
- If a page returns only roles already seen on the page before, that keyword stops, the run is marked Partial, and a line says so.

### Sort by date (built; needs a live check)
- Searches use Naukri's own `sort=f` (Freshness, newest first) and `jobAge=<days>`, taken from the address and request URLs you sent.
- `jobAge` counts whole days, so the "Only roles posted within (hours)" setting is rounded up to days for Naukri (24 hours is 1 day, 25 to 48 is 2). The exact hour limit is still applied to each role.
- No new setting.

### `jobscan naukri-details` (built)
- Opens the same private browser window as `jobscan naukri` but does no searching. It opens job pages only for Naukri roles that lack a description, were fetched within the descriptions window, and pass the Fit filters, up to "Job pages to open per run".
- `jobscan naukri` still reads job pages at the end of its run. The new command catches up on what was left over.
- It does not create a run entry, so it does not reset the "Naukri last run" reminder. Progress is printed and kept in the run log file. New descriptions are scored afterwards.
- With nothing missing it says so and opens no window. No new settings.

### Portal pickers on Eval and Config (built)
- **Eval:** the Portal tick-box filter is replaced by the same pills as Summary (All, LinkedIn, Naukri), one at a time. The choice is remembered in a cookie until you pick another. The CSV export follows the choice.
- **Config:** pills All, Common, LinkedIn only, Naukri only show one section at a time. The choice is remembered in the browser. Hidden sections stay in the form, so a save still sends every setting.
## Round 9: Tailored resume (built)

### Goal
For a chosen role, propose edits to your Word CV that match the role's description, let you approve them, then produce a Word file that looks exactly like your CV. Cover letter is deferred (a template will be shared later).

### Flow
1. **Role side panel:** one button, "Tailor resume". It only navigates. No status is kept in the panel.
   - No Word CV uploaded: opens Manage CV, Upload CV, with a message. Nothing is sent to the AI.
   - Word CV exists and the role has no earlier request: starts preparing changes, opens Manage CV, History.
   - The role already has an active request (preparing or waiting for review): opens History at that row. Nothing new starts.
   - The role has only finished requests (Ready, Failed, Discarded): starts a new request and a new row, keeping the old ones.
   - The button is disabled, with a one-line hint, only when the role has no description yet.
2. **History** shows the request move through: Preparing changes, Needs your review, Ready. It can also end as Failed (with the reason) or Discarded.
3. **Review changes:** each proposed change has a tick box, ticked by default, with before and after and a length check. A "Gaps" list shows what the role asks for that your CV lacks (never added).
4. **Generate resume with selected changes:** the Word file is made locally from the ticked changes. No AI is used in this step.
5. **Download** the .docx from History.

### Manage CV (renamed from CV)
- Two tabs: **Upload CV** and **History**.
- A red count on the "Manage CV" menu item shows how many requests need your review.

### Upload CV
- The original uploaded file is now kept on your machine, not only its text.
- Word (.docx) is the format for tailoring. PDF and text files can still be uploaded for scoring, but tailoring is off for them, with a message saying so.
- Uploading a new CV replaces the current one. A request still waiting for review that was based on the old CV is marked "CV changed, start again". Finished files are kept.

### History
- One row per request. A role can have several rows over time, each with its own files. Only one request per role can be active (preparing or waiting for review) at a time.
- Columns: requested time (IST), company, role (with portal and a link to the role), status, action.
- Statuses and actions:
  - Preparing changes: nothing to do. The page refreshes by itself.
  - Needs your review: Review changes.
  - Ready: Download .docx, and View changes.
  - Failed: the reason, and Try again (a new row).
  - Discarded: Start again (a new row).
- The role's title, company and description are saved with the row, since roles close.

### What may be changed
- **Professional summary:** wording only.
- **Core competencies:** the same items in a new order. No item added or removed.
- **Experience bullets:** the wording after the bold label, and the order of bullets within one job.
- **Never changed:** name and contact line, employer lines, job titles, dates, bold labels, every number and percentage, education, certifications, fonts, bullets, spacing.
- **New skills or experience are never added.** Anything the role wants that the CV lacks goes to the Gaps list only.
- **Check:** every number in a proposed text must already appear in the original paragraph. A proposal that fails is dropped.

### Format and length (very important)
- The Word file is edited in place: only text inside existing paragraphs changes, and the existing formatting of each paragraph is kept. Bullets are moved, not rebuilt.
- **Length rule:** a changed paragraph may never have more characters than the original. Anything longer is rejected before you see it. Reordered competencies keep the same length.
- **Page check:** if LibreOffice is installed on the computer, the original and the new file are both rendered and their page counts compared. A longer result is blocked.
- **Honest limit:** equal character count does not guarantee equal line breaks in every font. Open the file in Word once before sending.
- **Bold inside a sentence** (other than the label) is not carried over and can be fixed by hand.
- **Tested** on your real Word CV: bullet rewording, summary rewording, bullet reordering and competency reordering all kept the layout identical.

### AI service and privacy
- Any OpenAI-compatible service. Default: Groq, model openai/gpt-oss-120b (see Round 20). The address and model are settings.
- The key is read from a shell variable (default name GROQ_API_KEY). It is never stored by the app.
- Sent: the role's title, company and description, and your experience text. Not sent: name, phone, email, links.
- One AI call per request. Reviewing, ticking and generating cost nothing more. Discarding costs nothing more.
- Runs in the background, so the web app stays usable while it works.

### Failures (each shown in History with a plain reason)
- The AI service was busy (rate limit), or unreachable, or slow.
- The key is missing or refused.
- The reply could not be read, or every proposed change failed the checks.
- The role has no description, or the CV is not a Word file, or the CV file is missing.
- No change is made to your CV in any failure.

### Config
- New group "Tailoring" in Common: AI service address, model, key variable name. No other settings.

### Deferred
- Cover letter (template to come), chat modifications, PDF output (only the Word file is kept), tone options.

### Open points
- Whether Groq's free tier limits stay as they are. Switching provider is a setting change.
- Page-length check needs LibreOffice. Without it only the character rule applies.

## Round 10: Fit is saved when a role is scored (built)

- A role's Fit (Eligible or Excluded, with reasons) is saved when the role is considered for scoring, and the Roles tab shows that saved result.
- It does not change when the status changes, when time passes, or when Fit filter settings are edited later.
- It is worked out again only when the role is scored again: a new CV, a new or changed description, changed scoring settings, or Score now on the role.
- Status is no longer a Fit reason (it has its own column). The "Skip roles with these statuses" setting was removed.
- Roles not yet considered for scoring are still checked live, so changed Fit filters apply to them.
- Roles scored before this change got a one-off Fit worked out from their data, ignoring status and age.
- Eval's "add to Fit filters" therefore affects roles not yet scored and future roles; use Score now on a role to refresh one.

## Round 11: Email Sync (built)

### Goal
Read your Gmail and meeting invites, and update the status of roles you applied to. Anything unclear waits for your review.

### Mailbox access
- Gmail over IMAP with an app password. Read-only in practice: the tool never sends, deletes or moves mail.
- The password is kept in macOS Keychain and read from an environment variable, never saved in the app, the database or logs.
- Meeting invites arrive as email with an .ics attachment and are read the same way.

### When it runs
- Automatically every N hours (Config, default 4), and on "Sync now" at the top of the Email Sync tab.
- First sync reads the last 30 days (Config). Later syncs read only mail newer than the last one processed.
- Each email is processed once.

### Matching and deciding
- Only roles in an actionable status (Applied, Interview Ongoing) are candidates.
- Match by company name or sender domain, then role title. Several possible roles at one company means Review needed.
- Keyword rules decide clear mails. An unclear mail may be sent to the AI model (sender, subject and a short snippet only; switchable in Config).
- Mapping: interview invite or next round -> Interview Ongoing (auto). Rejection before interviews -> Initial screening rejected (review). Rejection after interviews -> Interview phase rejected (review). Offer or "proceed" after the final round -> Interview cleared (review). Role closed or on hold -> Closed (review).
- Only moves into Interview Ongoing are applied without review, and only when the match and the mail are both high confidence.
- A role is never moved backwards. No new statuses are added.
- Emails not matching any tracked role are ignored and counted.

### Email Sync tab
- Columns: Portal, Company, Job role, Previous status, Updated status, Reference email subject, Email date and sender, Confidence, Status updated on, Current status.
- Current status: Review needed, No pending action, Accepted, Discarded.
- Review needed rows have Accept and Discard. Accept applies the proposed status. Discard leaves it, or restores the previous status if it was already applied.
- Auto-applied rows have Undo. The tab has a red badge with the number of rows needing review.
- Filters: current status and portal. The role's side panel notes an automatic change.
- Plain messages for failures: not connected, sign-in refused, mailbox unreachable.
- Mock: sync-mock.html.

### Round 11: answers to common questions
- **First sync window:** 30 days. **Rejections:** always reviewed first, never auto-applied.
- **Interview rounds:** all map to Interview Ongoing. No new statuses.
- **"Sync now":** a button at the top of the Email Sync tab, with the last synced time beside it.
- **Shown per row:** email date and sender and confidence. No separate "reason" field for now.
- **Undo:** auto-applied rows have an Undo button. It restores the previous status, but only if the role still has the status the sync set. If you changed it yourself since, Undo only marks the row Discarded and leaves the role alone.
- **AI help for unclear emails (Config switch, default on):**
  - Sends only the sender, subject and the first few hundred characters of the body. Never the whole mailbox, and it is not saved.
  - With the switch off, unclear emails go straight to Review needed.
  - The AI only returns the stage it thinks the email shows and how sure it is. That appears as the row's Updated status (proposed) and Confidence. Current status stays "Review needed" until you act.
  - Model: the same service as resume tailoring (Groq, openai/gpt-oss-120b, same key and Config values). No extra key.
- **Confidence values: High, Medium, Low.**
  - **High:** the sender domain or the company name in the email matches exactly one open role, and the email wording is clear (for example an invite, or "we will not be moving forward").
  - **Medium:** the company matches but the role title is not confirmed, or the stage was decided by the AI.
  - **Low:** several open roles could match, the sender does not match the company, or the AI was unsure.
  - Only High confidence moves into Interview Ongoing are applied automatically. Everything else waits for review.
- **Effect on the Roles tab:** when a status is applied (automatically or on Accept) the role's status in Roles changes at once, so Roles, Summary counts and filters follow. Discarding a proposal changes nothing. Discarding or undoing an applied update restores the previous status under the rule above. The role's side panel notes "Status changed automatically on <date> (Email Sync)".
- **Accept after you changed the status yourself:** if the role's status is no longer the "previous status" shown, Accept does not overwrite it; the row is marked Discarded with a note.

## Round 12: Email Sync progress and a higher mail cap (built)

1. **Progress counter while a sync runs**
   - A line next to the Sync now button shows how far the run is: "Reading mail: 240 of 480", then "Checking new emails: 30 of 90".
   - Reading total: the inbox emails in the date window, known once Gmail's search returns. Checking total: emails not seen in earlier syncs.
   - Progress is kept in the sync's saved state and updated every few messages. The tab already refreshes every few seconds while a sync runs, so the counter updates by itself.
   - After the run, the existing summary line stays, for example "0 of 3 emails in the last sync did not match a tracked role".
   - No new settings.
2. **Higher mail cap**
   - The most emails read in one sync rises from 600 to 1500 (the newest first). It is not a setting.
   - If the window holds more than the cap, the counter says so, for example "1500 of 2100 (cap reached)", so older emails are never skipped silently.

## Round 13: Tailored cover letter (built)

### Goal
For a chosen role, write a cover letter in the layout and tone of your own Word template, let you review and edit it, then produce a Word file. Same journey as the tailored resume.

### Prerequisites
- A Word CV and a Word cover letter template, both uploaded. The template is a finished letter of yours (for example the Glean one); the app keeps it as the base, like the CV.
- The role has a description.
- Upload CV tab gets a second upload: "Cover letter template (Word)". Replacing it makes waiting cover letter requests "stale", as with the CV.

### Journey
- The role side panel has two buttons: "Tailor resume" and "Tailor cover letter". They only navigate.
- Cover letter button: no Word CV or no template -> Manage CV, Upload CV, with a message (nothing is sent to the AI). Otherwise a request is created, preparation starts in the background, and History opens.
- Only one active (preparing or in review) request per role per type. Finished requests allow a new row. Several rows per role and company are normal.
- History gets a **Type** column: Resume or Cover letter. All other columns and statuses stay as they are.

### What the AI writes, and what stays
- **Stays as in the template:** your name and contact line, the sign-off, "Dear Hiring Manager," and all formatting (fonts, bullets, spacing).
- **Filled automatically (no AI):** the date (today) and the company line.
- **Written by the AI:** the opening paragraph, the lead-in line, the bullets (bold label plus text) and the closing paragraph.
- **Bullets:** the AI chooses 5 to 7. New bullets copy the formatting of the template's bullets.
- **Facts rule:** only facts from the CV (and the template). Every number must appear in the CV or the template. No new employers, titles, dates or skills. What the role asks for that the CV does not show is listed as gaps and never written into the letter.
- **Length:** at most 2 pages. Checked with LibreOffice when installed; without it, a character cap close to two pages applies. A result longer than 2 pages is not generated.
- **One AI call per request.** Same AI service and key as the resume (Config, Tailoring). Only the role text, the CV's experience text and the template's wording are sent, never the name, phone, email or links.

### Review screen
- Each part (opening, lead-in, each bullet, closing) shows the proposed text in an editable box, next to the template's version.
- Each bullet has a tick (on by default). Unticked bullets are left out.
- You can edit any text before generating. Editing and ticking use no AI.
- Buttons: "Generate cover letter" and "Discard all". The checks above run when you generate; a failure keeps your edits and says why.
- Gaps list and the "Not changed, always" list are shown, as for the resume.
- Ready page: download the Word file, view the final text, start again (a new row).
- File name: `<template stem>_<Company>_<Role>.docx`.

### Deferred
- Hiring manager's name (the salutation stays "Dear Hiring Manager,"), chat modifications, PDF output.

## Round 14: Company sites (built)

Fetch relevant roles straight from the career pages of chosen companies (product companies and GCCs hiring aggressively), next to LinkedIn and Naukri.

### Summary
- New portal value **Company sites**. Roles from company career pages appear in the Roles tab like any other role.
- Companies and their career links are managed in Config. The list is expected to grow large.
- Fetched daily (automatic) and on demand (terminal command only, no button in the app).
- Uses the role keywords and filters you already have. Everything else (Fit, Score, Summary, Eval, resume, cover letter, Email Sync, follow-ups) works as it does today.

### How company career pages work
- Most companies host jobs on a hiring system (Greenhouse, Lever, Workday, Ashby, Jobvite, SmartRecruiters, Oracle Recruiting, Keka and others). Many publish a public job list for it, so reading it is simple and gentle.
- You paste the company's career link. The app works out the hiring system from the link and shows it.
- Companies with a fully custom career page cannot be read reliably. They are listed as **Not supported yet**, never skipped silently.
- Whether each public job list can be read can only be proven from your Mac, so every company row has a **Test** button that shows how many roles it found.

### Your first 7 companies (checked from public pages)
| Company | What I found | Plan |
|---|---|---|
| Mythic | Lever board, 29 open roles, 8 in Bangalore | Supported first |
| Arctic Wolf | Workday board (`arcticwolf.wd1.myworkdayjobs.com/External`) | Supported first |
| Target | Career site by Radancy; applications go to Workday (`target.wd5.myworkdayjobs.com/targetcareers`) | Treat as Workday, confirm with Test |
| Imagine Learning | Jobvite (`jobs.jobvite.com/imagine-learning`) | Supported in the first release |
| DoorDash | Own WordPress job site (`careersatdoordash.com/job-search/`, about 800 roles, 25 per page, no public job feed, no location filter). The `doordashusa` Greenhouse board is US only | Custom page, handled separately |
| Syneos Health | Own career site (`syneoshealth.com/clinical-corporate-careers/search/jobs/`); hiring system not visible | Custom page, handled separately |
| Tazapay | Zoho Recruit (`tazapay.zohorecruit.in/jobs/Careers`); the job list loads with scripts | Custom page, handled separately |

### Config: Company sites
**Company list**
- Columns: Company, Career link, Hiring system (detected, can be changed), On/Off, Last result, Roles found, Test, Remove.
- Shows **10 companies by default**. "Show 10 more" adds ten at a time, and "Open full list in a new tab" opens every company on its own page (with the same search, filters and buttons). When there are more than 10, a search box and filter chips appear: All, Working, Needs attention, Paused, Not supported yet.
- Companies needing attention are pinned to the top so they are never hidden by the 10-row limit. The rest are sorted by name.
- **Add company:** name + link (adding an existing name updates its link and tag). **Add many:** paste one `Name, link` per line.
- Optional **Tag** per company (for example GCC, Product, Services). A multi-select Tag dropdown filters by it (any of the ticked tags). Free text, never required.
- Pausing a company keeps its link but stops fetching.

**Supported hiring systems** (the readers behind the Hiring system column)
- Greenhouse, Lever, Ashby, Workday, Jobvite, Zoho Recruit, plus three added after the page survey (24 of the 247 companies): **SmartRecruiters**, **Oracle Recruiting** and **Keka**.
- Recognised from the career link, or from any link to them on the company's own career page. Several boards on one page: the first that answers is used (as for the others).
- **SmartRecruiters:** board = company name in the link (`jobs.smartrecruiters.com/<Company>`). Reads the public posting list, searched by each role keyword. Posting date and place come with the list; the description is fetched per new role. A company name SmartRecruiters does not know shows "SmartRecruiters has no jobs under this company name".
- **Oracle Recruiting:** board = the Oracle host plus the site name in the link (`...oraclecloud.com/hcmUI/CandidateExperience/en/sites/<Site>`). Reads the public requisition list, searched by each role keyword, newest first. A link without the site name is not recognised. A site with a custom name that Oracle does not accept as a site number shows the refusal under Needs attention.
- **Keka:** board = the company's Keka address (`<company>.keka.com`). Reads its public active job list. The list is read as a whole and filtered here. Field names are matched loosely because Keka does not document them; if none match, the row shows "The job list was not in the expected form".
- Shown in Config as `SmartRecruiters (Experian)`, `Oracle Recruiting (eeho, CX_1)`, `Keka (gokwik)`.
- None of the three has been run against the live sites yet. The Test button on your Mac is the first check; wrong field names are fixed from one failing example.
- Companies on other systems stay **Not supported yet** until their reader is built. Still not built after the survey: Phenom, Darwinbox, SuccessFactors, Freshteam, iCIMS, Workable, Eightfold and others (counts in the survey section below).

**Settings (Company sites only)**
- **Daily fetch:** on/off. Runs with the LinkedIn scan at the scheduled time (08:00), LinkedIn first, then company sites.
- **Locations to keep:** words matched against the job's location. Default: India, Bengaluru, Bangalore, Hyderabad, Pune, Chennai, Mumbai, Gurugram, Gurgaon, Noida, Delhi. Editable. (A per-company override is not built.)
- **Ignore roles older than:** days, default 60. Only where the company's list gives a posting date.
- **Pause between companies:** seconds, default 3.
- **Fetch descriptions:** on/off. Most lists include the description; where one does not, it is fetched per role, as for Naukri.
- **Roles per company per run:** safety cap, default 500.
- **Not repeated here:** role keywords, junior and deny words, years filter. The existing ones apply.

### What gets saved
- Only roles whose title matches your keywords **and** whose location matches the location words. Keywords only; no company-wide "all roles" mode.
- Same fields as other roles: title, company, location, description, link, fetched date. Portal = Company sites.
- A role's identity is company + the company's own job number, so a role is never stored twice.
- **"New":** if the company's list gives a posting date, that date is used. If not, a role counts as new on the day the app first sees it. The first fetch for a company therefore shows its current matches as new; after that, only genuinely new ones.
- **Possible duplicate:** the existing rule (same company, title and city) also works across portals. A role on LinkedIn and on the company site is shown twice, with the flag on both.
- Roles that disappear from a company's list are not deleted. They stay with their status. (Auto-closing is a later option.)

### Roles tab
- Portal dropdown gets **Company sites**. The Company column shows the company.
- Side panel link reads "Open on {Company} careers" (not "Open on LinkedIn").

### Summary, Eval and Config
- **Summary:** a Company sites pill beside LinkedIn and Naukri. The same tables, filtered. "Last successful run" includes it. One fetch across all companies is one run: Keywords column = companies done of total, Cards = jobs seen, Matched = keyword and location matches, New = new roles. A **Needs attention** line lists failed companies with the reason.
- **Eval:** a Company sites pill. Scores and your ratings for these roles are measured on their own and together under All.
- **Config:** a Company sites pill shows only this block and its settings.

### Needs attention
Shown in three places: next to the company in Config ("Failed: link not found, 28 Oct"), on the Summary pill ("2 companies need attention"), and at the end of the terminal run. Reasons in plain words:
- Link not found or changed.
- Hiring system not recognised.
- Blocked or too many requests (retried on the next run).
- Not supported yet.
A company with no matching roles is a normal result, not a failure.

### Running it
- `jobscan sites` fetches all companies now. `jobscan sites --company "Mythic"` fetches one.
- `jobscan schedule on` (Mac) runs LinkedIn first, then company sites. Naukri stays manual.
- Same safety rules as other scans: never saves bad data on a failure, partial runs are marked partial, same exit codes.
- Scoring runs afterwards for new Eligible roles, as for LinkedIn.

### Privacy and safety
- Only public career pages are read. No sign-in and no personal data are sent to companies.
- Requests are slow and spaced out. Companies that block or throttle are skipped for the run and shown under Needs attention.

### Build order
1. Release 1: Greenhouse, Lever, Workday and Jobvite readers, Config list with Test, `jobscan sites`, Roles tab value, Summary, Eval and Config pills, Needs attention, scheduling.
2. Later, separately: Ashby, then custom pages (DoorDash, Syneos, Tazapay and others). Until then these companies sit in the list as "Not supported yet".

### Decisions
- Ignore roles older than 60 days where a posting date is shown.
- Daily schedule runs LinkedIn and company sites together at 08:00. Naukri stays manual.
- Tag is a free-text label you type per company. It is used only for list filters (and optionally a Roles filter). It never affects fetching.
- Custom pages are handled separately from this release.

### Deferred
- Custom career pages (DoorDash, Syneos, Tazapay), Ashby, Zoho Recruit, Roles tab filter by Tag.
- Auto-closing roles that vanish from a company's list, per-company keywords, a "new companies" suggestions feed.

### Company sites survey (built)
- `jobscan sites --survey` reads each switched-on company that has no supported system, once, and saves `~/.jobscan/surveys/survey_<date>_<time>.csv`. It changes nothing in the app and fetches no roles.
- Columns: company, career link, tag, page (read, or blocked, not found, timed out, unreachable), systems found on the page (most mentioned first), likely system, JobPosting data entries in the page, visible text size.
- It prints a summary: likely system counts, pages with JobPosting data, pages not read by reason. The counts decide which readers to build next.
- First survey (247 companies): recognised 52, nothing recognised 135, not read 60 (not found 26, blocked 19, unreachable 8, other 4, timed out 3). Systems seen: Oracle Recruiting 10, Keka 10, Phenom 6, Darwinbox 5, SuccessFactors 4, SmartRecruiters 4, Freshteam 3, iCIMS 2, Workable 2, Eightfold 2, others 1 each. A generic JobPosting reader is not worth building (1 page).
- Result: SmartRecruiters, Oracle Recruiting and Keka readers built (see Supported hiring systems).

## Round 15: AI fit scoring (built; replaces keyword and meaning scoring)

### Decision
- An AI model reads your CV and the job description and returns Good, Partial or Bad. It replaces the keyword and meaning (embedding) score. Nothing is blended.
- One model only, no fallback. First choice: Mistral free tier (data-training opt-in accepted). Kept only if it scores well on your rated roles (see Trial).
- The exclusion filters (recency, years, seniority, excluded companies, status, title deny words, excluded industries) stay and run first. Excluded roles are not sent to the AI.
- The old scoring is switched off, not deleted. All its code (scoring, embeddings, the old Eval report, `jobscan eval`) and all its data (scores, ratings, embeddings) stay in place. One Config setting, Legacy scoring (default 0), brings it all back: the Scoring and Embeddings Config groups, the old score column and filters, the old Eval report and the Summary Scoring block. The hidden parts are behind this switch, not removed. Their values stay in the Config form so saving never resets them.

### Workflow: AI fit scoring (new)
```mermaid
flowchart TD
    A[Scan, jobscan score or Score button] --> B{AI scoring On and CV uploaded?}
    B -->|No| Z[Roles stay unscored]
    B -->|Yes| C{Exclusion filters}
    C -->|Excluded| X[Tagged Excluded, not sent to the AI]
    C -->|Eligible| D{Description 100 words or more, no current verdict?}
    D -->|No| N[Not scored]
    D -->|Yes| E{Daily cap left?}
    E -->|No| W[Waits for the next run]
    E -->|Yes| F[Trim only if over max words: company, benefits, legal first, requirements never]
    F --> G[One AI call: CV without contact details, Role focus, extra rules, posting]
    G --> H[AI labels each must-have Met, Partly or Missing with the CV line, role type yes or no, domain match, close or different]
    H --> I[App sets the band from the labels and Must-haves allowed missing]
    I --> J[App builds the one-line reason from the labels]
    J --> K[(Saved: labels, reason, fingerprint, trimmed flag)]
    K --> L[Roles tab: band pill with info icon. Side panel: checklist]
    L --> M[You rate Good or Poor]
    M --> O[Eval tab: your rating against the AI, disagreements]
```

### Workflow: old keyword and meaning scoring (kept behind Legacy scoring)
```mermaid
flowchart TD
    A([Scan fetches roles and descriptions]) --> B{Rule filter}
    B -->|Fails any rule| X[Tagged Excluded, no score]
    B -->|Passes| C{Description and CV present?}
    C -->|No| N[No score yet]
    C -->|Yes| D[Split description into sections and chunks of about 40 words. CV: one chunk per achievement]
    D --> E[Keyword score: IDF-weighted share of role terms found in the CV, local]
    D --> F[Meaning score: Gemini embeddings cached by text hash]
    F --> G[Cosine: closest CV chunk for each role chunk]
    G --> H[Average by section weight: requirement 2, responsibility 1, company 0]
    E --> I[Stretch raw 0.08 to 0.20 onto 0 to 100]
    H --> J[Stretch raw 0.50 to 0.85 onto 0 to 100]
    I --> K[Mix: 40% keyword and 60% meaning]
    J --> K
    K --> L{Band}
    L -->|70 or more| S1[Strong]
    L -->|50 to 69| S2[Partial]
    L -->|Below 50| S3[Weak]
    K --> M[(Saved: raw values and fingerprint, stale if CV or settings change)]
    R[Your Good and Poor ratings] --> V[Eval: AUC, best keyword share, best cut-off, worst misses]
    M --> V
```
- Rule filter checks (both workflows): recency, minimum years asked, junior words and levels, excluded companies, status already actioned, title deny words, excluded industries.

### What is sent and what comes back
- Sent: role title, company, location, the description, your CV text (name line, emails, links and phone numbers removed), your Role focus and Extra rules.
- Back (one call per role):
    - checklist: each must-have, Met / Partly / Missing, and the CV line that proves it
    - role type fit (yes or no, with a short note when no) and domain fit (match, close or different)
- The AI only labels. The app applies the band rules and builds the one-line reason from the labels, so the band and the reason always agree with the checklist and with the settings.

### Description length
- Max description words (default 3,000) is only a safety limit for rare very long pages. In a copy of your database (23 descriptions, 19 Oct 2026, LinkedIn only) the median was 551 words and the longest 1,424; 9% were over 1,200 and none over 2,000.
- It never cuts blindly. If a description is over the limit, it drops the least useful parts first: company blurb, benefits, equal-opportunity and legal text. Then the end of the rest. Requirement sections are never cut.
- A trimmed role shows a note in the side panel under the band: "Description trimmed: company, benefits and legal text left out". The Roles list shows nothing.

### Must-haves (no core or secondary split)
- **Must-have** = anything the posting states as required: "must", "required", "mandatory", "minimum", or a named tool, skill, domain, degree or certification in the requirements. "Preferred", "plus" and "good to have" are nice-to-haves: listed but never change the band.
- Years of experience are not judged by the AI. The Fit filters handle years.
- Similar items are merged, and at most 12 are listed.
- Each must-have is Met (a CV line shows it; with no CV line it is downgraded to Partly), Partly (related experience) or Missing (nothing on the CV). The AI never assumes a skill that is not on the CV. When unsure between two labels it picks the lower one.
- Matching is by meaning, not exact words. The AI reads the CV and the posting and understands that different wording can mean the same experience. That is what Partly is for. There is no separate embedding or similarity score, and no overall CV-to-description similarity check for now.
- **Role type** = the day-to-day work compared with your Role focus. It is the AI's reading of what the responsibilities really are, not a keyword or title match. A "Program Manager" who runs warehouse operations, a sales program role or a hands-on coding role is a wrong role type even when the title and some skills match. It is a yes or no. With no Role focus it is always yes. The quality of this check depends on how complete your Role focus is: write what you want, what you do not want, and the domains.
- **Domain** = the industry, match, close or different, judged against the domains in your Role focus.

### Band logic (applied by the app to the labels)
M = Must-haves allowed missing (Config, default 2).
1. Role type wrong: **Bad**. Nothing else is checked.
2. Description missing or under 100 words: Not scored.
3. Missing more than M: **Bad**.
4. Missing 1 to M: **Partial**.
5. Missing 0 and Partly 2 or more: **Partial**.
6. Missing 0 and Partly 0 or 1: **Good**. This includes a posting with no stated must-haves: it is then decided by role type and domain only.
7. Domain different: the band drops from Good to Partial. It never makes a role Bad on its own.
- Nice-to-haves, seniority and years never change the band.
- Trade-off: a single missing deal-breaker (for example a required certification) gives Partial, not Bad. Set M to 0 or 1 to be stricter.
- Because the app sets the band, changing M changes bands at once, with no new AI call.

### When it runs
- After each scan, on `jobscan score`, and from the side-panel Score button.
- Only Eligible roles that have a description of 100 words or more and no current verdict. The Score button scores that one role whatever its Fit.
- A verdict is current for the same role (title, company, location, description), CV, model, Role focus, Extra rules and Max description words. Role focus is text you write in Config; it changes only when you edit it. A change to any of these marks the verdict out of date; it is redone on the next run. Must-haves allowed missing is not one of them.
- Newest first, one call per role, within the daily cap and the per-minute pace. The rest wait for the next run.
- The key comes from a terminal variable (default MISTRAL_API_KEY), like Tailoring. A scan or scheduled run started where the variable is not set reports "The AI key is missing" and leaves roles unscored. The scan is unaffected.
- A scoring failure never fails a scan.

### Failures (shown in plain words)
- The AI service was busy, slow or unreachable, or the key was refused: the run stops, roles stay Not scored and are retried next run.
- The reply could not be read: one retry, then that role is Not scored and the run continues.
- No description yet, or under 100 words: Not scored.
- Daily cap reached: the rest wait for tomorrow.
- The side panel shows the last error for a role that is not scored.

### Config (new group "Fit scoring (AI)")
- AI scoring: 1 or 0. 0 leaves roles unscored; the exclusion filters still work.
- AI service address (default https://api.mistral.ai/v1), model (default mistral-small-latest; confirm in your Mistral console that it is free and suits the task), key variable name (default MISTRAL_API_KEY).
- Role focus: free text, the comprehensive description of what you want and do not want. A default is pre-filled from your background; edit it.
- Extra rules: free text added to the rules.
- Must-haves allowed missing (default 2).
- Most description words sent (default 3,000): the safety limit above.
- Most AI calls per 24 hours (default 150): stops a first run with a big backlog from using the whole day. 150 covers 100 roles a day plus retries.
- AI calls per minute (default 4): the pace. Your Mistral account allows 20,000 tokens a minute, about 4 to 5 roles a minute at about 3,500 tokens each (100 roles take about 25 minutes). The 429 "busy" error is what a faster pace causes. A rate-limit error in a batch run waits a minute and retries once (Round 16).
- Legacy scoring: 0 or 1, as in Decision.
- Unchanged: the Fit filters group (including years), Excluded industries and Tailoring.
- The old Scoring and Embeddings groups are hidden unless Legacy scoring is 1.

### Roles tab
- The Score column shows Good, Partial or Bad as a coloured pill, with an info icon (i) that shows the reason on hover. A role with no verdict shows a dash. There is no separate reason column.
- Filters: Good, Partial, Bad, Not scored. Sort by Score: Good, Partial, Bad, Not scored (newest first inside each band).
- Side panel: band pill with the info icon, the reason, an expandable checklist (hover a Met item for the CV line), the trimmed note when it applies, a Score / Re-score button, and your rating.
- With Legacy scoring on, the old Strong, Partial and Weak display returns.

### Eval tab (kept, rebuilt as the human check)
- The old eval report (AUC, keyword share, cut-offs) and `jobscan eval` are kept in code and data and show again when Legacy scoring is 1. Off, `jobscan eval` says so and the tab shows the human check below.
- Your rating is the human eval: 👍 Good or 👎 Poor in the side panel. A role is "rated" only when you give one of these.
- The page shows:
    - Roles AI-scored, with the split Good, Partial, Bad.
    - Roles AI-scored and rated by you.
    - Roles waiting to be scored, with the reason (no description, error on the last try, daily cap reached, next run), the count of out-of-date verdicts, and AI calls used in the last 24 hours against the cap.
    - A pivot: rows are your rating (Good, Poor), columns are the AI band (Good, Partial, Bad), with totals. Each count opens the roles in it.
    - Good roles AI scored lowest (your 👍 roles, AI Bad first, then Partial).
    - Bad roles AI scored highest (your 👎 roles, AI Good first, then Partial).
    - Search phrases, Deny word ideas, Industry ideas (as before).
    - "Directional only" until at least 5 Good and 5 Poor rated roles and 20 in all.
- Agreement means AI Good with your 👍, and AI Bad with your 👎. AI Partial is in between and is not counted as agree or disagree.
- Portal chips (All, LinkedIn, Naukri, Company sites) work as before.

### Summary tab
- Stays as it is, except the old Scoring block is hidden unless Legacy scoring is 1.

### Trial and model choice
- After the build, score about 20 of your rated roles and read the pivot. If Good roles often land on Bad, or Poor roles on Good, change Role focus, Extra rules or the model and re-score.
- Mistral's performance on this task is not known yet. It is judged on that pivot.

### Privacy
- The CV (without name, phone, email and links) and the description go to Mistral. The free Experiment plan requires opting in to data training; you accepted this. Cost: zero.

### Providers and limits
- Provider and model limits are kept in `docs/HIGH_LEVEL_DESIGN.md` (section "Model providers and limits").

### Key questions discussed
- **Why AI only, not on top of keyword and meaning?** With the AI reading the CV and the posting, the embedding steps were redundant. The old logic scored irrelevant roles high when the must-haves sat only in the description.
- **Token use?** About 3,500 tokens a role, about 350K a day at 100 roles (estimate). Embeddings used about 70K.
- **Could trimming drop needed text?** Only above 3,000 words, and requirements are never cut.
- **Core versus secondary must-haves?** Dropped. Every must-have counts the same; the role type check catches wrong kinds of job.
- **No must-haves in the posting?** No effect on the score; role type and domain decide.
- **Role type check: how does it match?** The AI's semantic reading of the day-to-day work against your Role focus, a yes or no. No keywords, no embeddings.
- **Overall CV versus description semantic check?** Not included for now.
- **Years?** Removed from the AI. The Fit filters keep the minimum-years rule. It only drops roles asking for fewer years than the minimum; there is no upper limit.
- **Can Role focus change on its own?** No. Only you edit it. A change marks scores out of date.
- **Why 150 calls a day and 30 a minute?** 150 covers 100 roles plus retries. The old 30 a minute default assumed Mistral's 1 request a second was the only limit; your account's 20,000 tokens a minute is tighter, so the default is now 4 a minute.
- **What do the max words and daily cap do?** Words: a safety limit on text sent. Cap: the most AI calls in 24 hours.
- **Fallback model?** None. A single model.
- **Evals?** Kept simple: your 👍 and 👎 are the human eval, shown as a pivot against the AI band.
- **Old code?** Kept behind Legacy scoring, with its data.

### Deferred
- An overall CV-to-description similarity check.
- A maximum-years filter in the Fit filters (a role asking 20+ years still passes today).
- Batching several roles in one call.

## Round 16: AI call log and Langfuse push (built; first live push confirmed on Langfuse Cloud, Nov 2026)

Two options, built in this order. Option 1 needs no outside service. Option 2 is opt-in and off by default. Agreed: default 4 calls a minute, one wait-and-retry on a rate-limit error in batch runs only (not on the single-role Score button, because the app serves one request at a time and a minute's wait would freeze it), and no description text sent to Langfuse by default.

### Why
- Rate-limit and refusal errors this week (HTTP 429 with a limit of 0, a 400 with no explanation, a reasoning model using its whole reply budget on thinking) were found by hand with curl. The app showed only "HTTP 400".
- Real token use per call is unknown (3,500 is an estimate), and Mistral's limit on this account is 20,000 tokens a minute.

### Option 1: AI call log in the Eval tab
**What is stored, per scoring call** (extends the `ai_calls` table; a migration adds columns, no existing rows change):
- model, HTTP status, the provider's own error message (cut to 300 characters, with the key value removed if it ever appears), time taken in milliseconds, tokens in, tokens out.
- No request text, no CV, no description, no reply text is stored here.
- Only scoring calls are logged. Tailoring is out of scope for now, and the daily cap keeps counting only scoring calls.

**Eval tab, new section "AI calls"** (mock sent with this round):
- Period: 24 hours, 7 days (default) or 30 days.
- Summary: calls, how many ok, rate-limited and other errors; median and slowest time; average and largest tokens in, average tokens out; busiest minute in tokens (compare it with your service's limit; the app does not hold that number).
- By model: calls, ok, errors, median seconds, average tokens in and out.
- Recent failures: the last 10, with time, role, model and the provider's message.
- Times shown in IST.

**Role side panel:** one line under the score: "Scored <date> by <model> in <seconds>, <tokens> in, <tokens> out."

**Error messages:** when a call is refused, the message on screen includes the provider's explanation. Mistral puts it at the top level of its reply (`message`), which the app does not read today; both forms will be read.

**Built with this round:**
1. Default "AI calls per minute" changes from 30 to 4, because the account allows 20,000 tokens a minute.
2. In batch runs (`jobscan score`, after a scan), a rate-limit error waits one minute and retries once instead of stopping the run. The single-role Score button shows the message and does not wait.
3. Not built, if wanted later: pace by tokens actually used, using the count in each reply.

**Not included:** reasoning models (for example `mistral-large-4`) return their answer inside "thinking" blocks and spend the reply budget on thinking. They are not supported. Use a non-reasoning model such as `ministral-14b-2512`.

### Option 2: scheduled push to Langfuse (opt-in)
**What it is:** a command, `jobscan push-traces`, that reads new rows from the local database and sends them to a Langfuse Cloud project. It also runs at the end of the daily scheduled run when switched on. The app never talks to Langfuse while scoring, so a Langfuse outage cannot affect scoring.

**What is sent, per scoring call (one trace each):**
- Time, model, time taken, tokens in and out, status and error message.
- The labels the AI returned (the must-have checks) and the computed band and reason.
- Role title and company. Portal and job id as tags. Prompt version.
- Your 👍/👎 rating, sent as a score on that trace (1 for Good, 0 for Poor), with a second score for agree or disagree with the AI band. If you change a rating later, the score is updated.

**Not sent by default:** the CV text and the full job description. A Config switch "Send role text" (default 0) would add the description; the CV is never sent.

**Config group "Tracing (Langfuse)":** On or off (default off), service address (default https://cloud.langfuse.com), and the names of the variables holding the public and secret keys (defaults `LANGFUSE_PUBLIC_KEY` and `LANGFUSE_SECRET_KEY`).

**Keys:** from terminal variables, like the Mistral key. For the scheduled job, from two Keychain items, `jobscan-langfuse-public` and `jobscan-langfuse-secret`. Keys are never stored in the database, a log or a config value.

**Behaviour:**
- Each call is pushed once. A call is marked pushed only after Langfuse accepts it, so a failed run is retried next time. Trace ids are derived from the call, so a repeat cannot create a duplicate.
- Pushed in batches of 100.
- The Eval tab shows "Last push: date, N calls sent" or the last error.
- If the keys are missing, the command says so and sends nothing. The daily job notes it and carries on.

**Volume:** about 100 calls a day, so about 3,000 traces a month plus ratings. The free Hobby plan allows 50,000 units a month and keeps 30 days of data. Check the usage meter after the first week.

**Assumptions to check on the first real push:**
- Langfuse accepts past timestamps on traces sent in a batch. Not verified.
- The Langfuse OpenTelemetry endpoint (`/api/public/otel`) is the supported way in; its older ingestion API is deprecated and is due to be shut down on Langfuse Cloud on 16 November 2026, so it is not used.
- Hobby's request rate limit is not published on the pages I read. Batches of 100 with a short pause between them keep well inside any normal limit.

**Privacy:** Langfuse is a third party. With the defaults, only labels, titles, companies, numbers and your ratings leave your computer.

**Not included:** live per-call tracing, Phoenix, trajectory and convergence measures (the scanner has no agent loop to measure), tailoring calls, and sending the CV.

### Ratings sent as scores (Langfuse)
Two numeric scores (0 or 1) are attached to a role's scoring trace.

**`human_rating`: what you rated**
- 1 = you rated the role Good.
- 0 = you rated the role Poor.
- Sent for every rated role that has a sent trace.

**`agrees_with_ai`: did you and the AI band agree**

| You rated | AI band | Value |
|---|---|---|
| Good | Good | 1 (agree) |
| Poor | Bad | 1 (agree) |
| Good | Bad | 0 (disagree) |
| Poor | Good | 0 (disagree) |
| Either | Partial | No score. The trace and `human_rating` are still sent. |

**Rules**
- The name is fixed. The outcome is in the Value and Comment columns, for example "You rated it Good; the AI said Bad". One name keeps the average value equal to your agreement rate.
- A rating needs a role with a current AI score and a sent trace. No AI score, or only failed calls, means nothing is sent for that role. It is sent on a later push once the role is scored.
- A score is sent again only if your rating or the AI band changes.
- Timestamps on scores are the time they were sent, not the time you rated.

**Where to look in Langfuse:** Evaluation, Scores. Or the Tracing search bar, for example `scores.agrees_with_ai:0` to list disagreements.

**Errors:** a failed call is sent as a trace with the error text (300 characters) as its status message and the HTTP status as metadata `http_status`.

### Key questions discussed
- **What does "104 traces" mean after `jobscan push-traces`?** 104 AI calls, not 104 roles. Each call is one trace, and the log counts every call: failed ones (the 429 and 400 errors), re-scores, and the retry of an unreadable reply. Roles with a score are on the Eval tab ("Roles AI-scored"); calls are in its "AI calls" section.
- **Why does the command print nothing for a while after the traces?** It is sending your ratings. Each rated role sends two scores about 2.5 seconds apart (Langfuse Hobby allows about 30 general API requests a minute), so about 5 seconds per rated role. It prints `Langfuse push: N traces and M ratings sent` at the end. Ctrl+C is safe: sent traces stay marked as sent, and each rating is recorded only after Langfuse accepts it. Progress lines during the ratings phase are not built yet.
- **What is the "ratings" number (for example 25)?** The number of roles whose Good/Poor rating was sent, not the number of scores. Each role sends `human_rating`, plus `agrees_with_ai` when the AI band is Good or Bad (not when Partial), so Langfuse holds between 25 and 50 scores for 25 roles.
- **Which rated roles are included?** Only roles you rated that also have a current AI score, whose scoring call was sent. The order does not matter (rating first or score first). Roles you rated that have no AI score are skipped, because there is no trace to attach the rating to. To include them, run `jobscan score`, then `jobscan push-traces` again. A role is sent again only if its rating changes or it is re-scored. Check: the count should match "Roles AI-scored and rated by you" on the Eval tab.
- **Could hosted Langfuse read the local database or GitHub?** No. It only receives data pushed to it. Uploading the database to GitHub would put CV and role data in a third-party repo and Langfuse would not read it anyway.
- **Why not Phoenix?** About 790 MB and 146 packages to install, a server to run, and its trajectory tools do not apply to a single-call pipeline.
- **Why not LangSmith?** Free plan is 5,000 traces a month with 14 days of data, which is tight with retries.

### Built details, Round 16
- **Commands:** `jobscan push-traces` (needs Config, Tracing (Langfuse), "Send traces to Langfuse" = 1, and the two key variables set in the terminal). The daily job runs it last when switched on, reading the keys from the Keychain items `jobscan-langfuse-public` and `jobscan-langfuse-secret`. A failed push notifies but never changes the daily job's result.
- **Reasoning models:** if a model returns thinking blocks plus an answer block, the answer is used. If it returns only thinking (its reply budget ran out), the message says to choose a model that does not reason.
- **Rated roles:** a rating is sent as two scores on the trace that made the current AI score: `human_rating` (1 Good, 0 Poor) and `agrees_with_ai` (1 or 0; not sent when the AI band is Partial). Scores go about 2.5 seconds apart, since Hobby's general API limit is about 30 requests a minute (from Langfuse's pricing page; the Scores endpoint is assumed to count against it).
- **Unverified until the first real push:** that Langfuse accepts past timestamps on traces sent in a batch; that the attribute names used (from Langfuse's OpenTelemetry mapping table) show model, tokens, input and output as expected; that the Scores endpoint accepts the body used (`id`, `traceId`, `name`, `value`, `dataType`, `comment`). The code was tested only against a fake server. If Langfuse shows nothing or an error appears on the Eval page, send me the message.


## Round 17: re-scoring on purpose, and the Eval count panel (built)

### Why
- Changing the role focus (or model, CV, extra rules) marks every saved AI verdict out of date. Before this round the daily job and each scan then re-scored up to the daily cap of old roles, spending calls and changing ratings without being asked.
- On the Eval page, clicking a count opened the role list inside the table row, which stretched the row and put the list under the wrong column.

### Decisions
- **Daily job, scans and `jobscan score`** score only roles with no AI verdict yet. A role whose verdict is out of date keeps its old verdict and its old band, shown as "out of date", so nothing drops out of the Roles tab.
- **`jobscan score --stale`** also scores again the out-of-date roles. The daily cap and the calls-per-minute pace still apply; leftovers carry over to the next run.
- **Score button on a role** always re-scores that one role (unchanged).
- **No "Re-score stale roles" button** on the Eval page (decided against: it would run a long batch from the browser while the app is busy).
- **A run that leaves out-of-date roles alone says so:** "N role(s) were scored under older settings and are left as they are. Run jobscan score --stale to score them again."
- **Unchanged:** what makes a verdict out of date (model, CV, role text, role focus, extra rules, word limit). The Eval comparison still counts only roles with a current verdict, so after a role-focus change the Eval table shrinks until those roles are re-scored.
- **Eval count panel (option A):** clicking a count highlights it and lists its roles in one panel under the table, titled for example "You: Good · AI: Partial (3 roles)", with a close link. Clicking the count again, or close, hides it. Only one panel is open at a time. Counts of 0 are not clickable.

### Built details
- `AiScorer(rescore_stale=False)`; `AiRunResult.stale_kept` counts the roles left alone. `ai_score(..., rescore_stale)` and `cmd_score(..., rescore_stale)` pass the flag from `--stale`. A single-role run (`only=`) is not affected by the flag.
- The Config help text and the role-panel note now point to `jobscan score --stale` and the Score button.
- The panel is `static/cellpanel.js` plus `.cell-panel` styles; without JavaScript all panels stay visible under the table.
- Legacy (keyword and meaning) scoring is unchanged and still redoes out-of-date scores.

### Key questions discussed
- **Does the AI's rating drop the wider skills list from "Bad"?** Skills you list as things you can do are meant as a floor (not Bad because of them), not a boost; the exclusions (sales, operations, hands-on engineering, HR or event roles, pure product) still win. This is a prompt instruction, so the model follows it most of the time, not always; check on the Eval page after re-scoring.

## Round 18: Role panel, "Add details" link (built)

### Why
- The role panel was long. Follow-up, contact and comment fields pushed the Save button off screen and forced vertical scrolling.

### Decisions
- **Always visible:** Status, Applied On and the Save button.
- **Collapsed under a link:** Follow-up (Needed and Next follow-up), Contact person, Email, Phone, LinkedIn profile and Comments. Comments is not kept outside the collapse.
- **Link label:** "Add details" when all of those fields are empty; "Edit details" when any of them has a value.
- **Default state:** collapsed when empty. The section opens by itself when any of those fields has a value, and when Save fails with an error in one of them, so the message is seen.
- **Behaviour:** clicking the link opens and closes the section. Save still saves every field, collapsed or not. The mail and LinkedIn icons sit next to their fields and show once the section is open.
- **Not changed:** the Follow-up filters on the Roles tab, and the layout of the fields once open.

### Built details
- It is an HTML details element in `_role_form.html` (no script). The open state and the label are computed on the server from the saved values and the form errors. Styles: `details.more-details` in `style.css`.
- Tests in `tests/test_web_followup.py`: collapsed and "Add details" when empty; open and "Edit details" when data exists; open on a field error.
- **Status change note:** after a status is changed on the Roles list, the row says only "Saved ✓". The extra text "(no longer matches this filter)" is removed. The row is still dimmed when its new status is outside the current status filter.

## Round 19: Modify CV & Cover Letter tidy-up (built)

### Why
- The Upload CV and Cover letter tabs show text and rows that no longer apply (Gemini, old chunking, roles waiting), need two clicks to upload, and give no way to see or download what was uploaded.

### Decisions
- **Word files only** for both the CV and the cover letter. PDF, text and Markdown uploads are no longer accepted. Reason: tailoring copies the Word layout, so only Word works for both.
- **One click to upload:** choosing a file uploads it at once. The separate upload button is removed. A wrong file is fixed by choosing another one.
- **No hint line:** nothing is shown under the file chooser (no "Uploads as soon as you pick the file" text).
- **Rename:** the menu item and the page heading change from "Manage CV" to "Modify CV & Cover Letter" on all four pages (Upload CV, Cover letter, Modification History and the review page). Window titles follow, for example "Modify CV & Cover Letter: Modification History". The red review count stays on the menu item.
- **Tabs:** the History tab is renamed "Modification History" and moves to the first position, so the order is Modification History, Upload CV, Cover letter. The red review count stays on it.
- **Menu landing:** the "Modify CV & Cover Letter" menu item opens the first tab, Modification History.
- **Other wording:** visible "Tailor" wording follows the new names: review page titles ("Modify CV", "Modify cover letter"), the "Resume tailoring" row (now "CV modification"), the empty-history text, the back link ("Back to Modification History") and the messages shown when a request cannot start.
- **Role panel buttons (Roles tab):** "Tailor resume" becomes "Modify CV" and "Tailor cover letter" becomes "Modify cover letter". The arrows and the disabled rule stay as they are.
- **Upload CV tab, kept:** File (name and Download), Uploaded (IST), Length (word count only), Resume tailoring.
- **Upload CV tab, removed:**
  - the sentence "Used to rank roles by fit... Gemini embedding service" (the README's Privacy section covers this);
  - the Roles waiting row;
  - the Gemini key row;
  - "split into N chunks", "How the CV was split" and "Show the N chunks". These belong to the old scoring and appear only when Legacy scoring is on.
- **Cover letter tab, removed:** the line "Your finished letter as a Word file. Cover letters keep its layout...".
- **Cover letter tab, kept:** File (name and Download), Uploaded (IST), Cover letters (Available or the reason it cannot be used).
- **Existing CV:** a CV already uploaded keeps working. If its original Word file was never kept (an older PDF or text upload), the File line shows the name without a Download link until a Word file is uploaded.
- **Unchanged:** replacing the CV or cover letter still marks existing AI verdicts out of date (they are re-scored only on purpose, as in Round 17).

### Key questions discussed
- **Why no PDF for the cover letter?** Cover-letter tailoring copies the Word letter's layout, name, greeting and sign-off, which a PDF cannot provide.
- **Why not keep PDF and text CVs?** Only a Word file serves both scoring and resume tailoring, so one format keeps the page simple.

### Built details, Round 19
- **Routes:** `GET /cv/file` and `GET /cv/template/file` send the stored original Word file as a download (404 if none). `POST /cv` and `POST /cv/template` accept only `.docx`; other types are refused with "Upload a Word (.docx) file."
- **One click:** `static/autoupload.js` submits the form when a file is chosen. Without JavaScript the chooser alone would not upload.
- **CV saved message:** with Legacy scoring off: "CV saved. Roles scored earlier are now out of date. Run jobscan score --stale to score them again." With Legacy scoring on, the old chunk and waiting-role message stays.
- **CV with no stored original** (older PDF or text upload): the File row shows the name and a note, with no Download link.
- **README** still says "Manage CV" in two places; it is changed only when you ask.

## Round 20: CV and cover letter modification on Groq (built)

### Decisions
- The default provider for modifying the CV and cover letter changes from Cerebras to Groq. Model: `openai/gpt-oss-120b`. Base URL: `https://api.groq.com/openai/v1`. Key variable: `GROQ_API_KEY` (set in the terminal before `jobscan serve`, never stored).
- The provider, model and key variable stay editable in Config, Tailoring. A value already saved in Config overrides the new defaults.
- Why Groq: the same gpt-oss-120b model, offered with a free plan.

### Known limit (not yet handled)
- Groq's free plan shows 30 requests a minute, 1,000 a day, **8,000 tokens a minute** and 200,000 a day for this model (a third-party page that read Groq's table on 6 Nov 2026; check Config limits in the Groq console).
- A modification request sends the CV and role text (about 3,000 tokens, an estimate) and asks for up to 8,000 tokens in reply, so one request may be refused for size. If so, the reply size for modification requests would need to be capped lower. Not changed yet; to be decided after a first real run.

## Round 21: Read-only role panel on Modification History (built)

### Decisions
- **Where:** Modify CV & Cover Letter, Modification History tab only. No other tab changes.
- **Trigger:** "open role" in the Role column opens a side panel on the same page. It no longer goes to the role page. The Modification History page stays in place behind the panel.
- **Confirmed:** the "Open on portal" link is not kept; the "Read only" tag beside the company line stays.
- **Panel:** the same side panel as the Roles tab, showing the same role details, but read-only.
- **Behavior kept from the Roles tab:** row highlight while open; close with ×, Esc or a click outside; Up and Down arrows move to the previous or next row of the history list; the panel scrolls on its own.
- **A role with several requests:** each row opens the same role. Arrow keys move by row.

### What the panel shows (all as plain text)
- Title; company, location, portal and job id.
- Posted (IST), Fetched (IST), Matched phrase, Fit filter, Fit score and verdict (with reason), Your rating (shown as "Good", "Poor" or "Not rated").
- Seniority, employment type, job function and industries when present.
- Job description (scrollable).
- Status, Applied On, Follow-up (Needed or not), Next follow-up, Contact person, Email, Phone, LinkedIn profile, Comments, as text. Empty ones are left out. No "Add details" fold.

### What the panel does not have
- No inputs, no Save, no "Saved ✓" note, no "unsaved changes" prompt.
- No Score or Re-score button; no Good, Poor or Clear buttons.
- No Modify CV or Modify cover letter buttons.
- No "Open on <portal>" link and no mail or LinkedIn links. Nothing in the panel takes the user to another page.

### Rules
- Read-only is enforced on the server too: the panel request for this view returns a page without forms, so nothing can be saved from it.
- The Roles tab panel is unchanged.
- The role page itself (/role/...) is unchanged; only the link on Modification History stops using it.
- Without JavaScript the link still opens the role page, as today.

### Tests planned
- The read-only panel has no form, input, button or external link.
- The Roles panel still has its forms.
- "open role" on history carries the panel address and the read-only flag.

### Built details, Round 21
- `GET /roles/<portal>/<job_id>?partial=1&readonly=1` returns `_role_readonly.html` (no forms, inputs, buttons or links). Without `readonly`, the Roles panel is unchanged.
- `history.html`: each row carries `class="row"`, `data-link-only` and `data-panel`; "open role" has class `row-link`; the panel markup and `panel.js` are included.
- `panel.js`: a row marked `data-link-only` opens the panel only from its "open role" link, not from a click elsewhere in the row.

## Round 22: Fit score rules, reason line, domain tag, tooltip and pacing (built)

Terms: role focus, must-haves (Met, Partly, Missing), fit score (Good, Partial, Bad). Flowcharts: `docs/FIT_SCORE_LOGIC.md`.

### Decisions
- **Fit score rules:**
  - Bad only when must-haves Missing exceed `x` ("Must-haves allowed missing" in Config).
  - Otherwise Partial when the role focus match is no, any must-have is Missing, or any is Partly.
  - Otherwise Good.
  - With `x` = 3, 3 missing is Partial and 4 missing is Bad.
- **Role focus mismatch:** gives Partial, not Bad. It is no longer a hard gate.
- **Domain:** no effect on the fit score. Shown as a tag ("Domain: match, close or different") beside the fit score in the Roles list and the role panel.
- **Reason line:** only two texts:
  - "Role focus mismatch: <role focus note>" (or "Role focus mismatch." with no note).
  - "Role focus matched".
  - Missing and Partly must-haves show only in the must-haves section of the role panel.
- **Old verdicts:** the fit score and reason line are worked out when a role is shown, so verdicts saved earlier show the new rules and wording at once. No re-scoring and no database change.
- **Evidence tooltip:** the evidence line of a Met must-have now uses the app's own tooltip, with a dotted underline on the status. The browser's own tooltip did not show.
- **Daily call cap removed:** the setting "Most AI calls per 24 hours" is gone. A saved value is ignored. The pace limit is "AI calls per minute".
- **Calls per minute:** an info icon says the value comes from the model's requests-per-minute limit.
- **Eval:** the "AI calls in the last 24 hours" line shows the count only, with no cap.

### Unchanged
- The AI prompt, the fingerprint and the rule that a Met with no evidence becomes Partly.
- Stale verdicts are re-scored only on purpose.

### Not done (option)
- Checking that the evidence line exists in the CV. Not requested.

## Round 23: Email Sync accuracy (built)

Full logic, flowcharts and state diagrams: `docs/EMAIL_SYNC_REQUIREMENTS.md`.

- **Whole-word wording:** stage phrases match whole words only. "around 10 am" no longer counts as "round 1".
- **Company matching:** the sender domain must contain the company name as a whole part (`jobs.youtrip.com`), or the name next to careers, jobs, hr, talent, recruit, recruiting or hiring. "Pte", "Pty", "GmbH" and "Plc" are dropped from names.
- **One window:** the stage and the company are both read from the subject and the first 3000 characters. The AI still sees 400.
- **Interview cleared:** a rejection or a closure on such a role creates a review row. Interview and offer mail do nothing.
- **Equal titles:** the row says "N roles at this company match equally. Check the role."
- **No stage wording:** mail from a company you applied to goes to the AI. Only a stage the AI is sure of creates a review row. "none", unsure and failed calls create nothing.
- **Unclear mail:** an AI answer of "none" and sure is ignored. "none" but unsure, or a failed call, keeps a Low review row.
- **One retry:** a failed AI call or an unreadable reply is tried once more after 5 seconds. A refused key or wrong address is not retried.
- **Unchanged:** only a High confidence move into Interview Ongoing is automatic. The AI never applies a change by itself.

## Round 24: Email Sync paused

Email Sync is switched off. Reasons: it was not reliable enough (missed relevant mail, some wrong matches), and the effort to fix it was not planned.

- **Hidden:** the Email Sync tab, its pages, the Config settings, the `sync` command and the scheduled sync.
- **Kept:** the code modules, the database tables and the saved data. The role page still shows past automatic changes.
- **Switch back on:** search the code for `EMAIL-SYNC-PAUSED` and remove the comments. Details in `docs/EMAIL_SYNC_REQUIREMENTS.md`.
- **Config:** saving the page uses the default Email Sync values, because those fields are not shown.

## Round 25: Langfuse switches (built; live check pending)

Interview tracing details: `docs/INTERVIEW_PREP_REQUIREMENTS.md`, section 4.M.

- **Two separate switches,** both on by default: "Send traces to Langfuse" (fit scoring) and "Send interview traces".
- **Changed default:** the fit scoring switch was off (Round 16). It is now on.
- **Keys still needed:** nothing is sent until the Langfuse key variables are set.
- **What leaves:** unchanged for fit scoring. For interviews: numbers and labels only, no text.
- **Interviews are sent at once:** when feedback is ready, the app sends the interview trace in the background. The daily run and the push command are the backup. Fit scoring stays on the daily run.
- **Build note:** the push command must run when either switch is on.

## Round 26: Search window in hours (built)

- **Config page:** "Posted within (hours)", whole hours, 1 to 720. It was "Posted within (seconds)".
- **Saved setting:** `time_window_hours`. The scan still sends seconds to LinkedIn (hours x 3,600).
- **Older saved value:** a Config that holds `time_window_seconds` is read as hours, rounded, at least 1. For example 50,400 shows as 14.
- **Verified value:** still 24 hours only. The check command warns for any other value.
- **Messages:** the check command and the scan notes now say hours.


## Round 27: Several search locations (built)

- **Config page:** "Location" and "Geo ID" take comma-separated lists, same order and count. Example: `India, United Arab Emirates, Saudi Arabia` and `102713980, 104305776, 100459316`.
- **Checks:** a count mismatch, an empty name or a non-digit ID shows an error on the page. At most 10 locations. Names cannot hold commas. Existing single values work as before.
- **Scan order:** location by location. All keywords run in one location, then the next location.
- **Run records:** with more than one location, each row shows `keyword (location)`. With one location, rows are unchanged. The keyword total is keywords x locations.
- **Unchanged:** pacing, page cap, match rules, duplicate skipping. A throttle abort stops the whole run.
- **Scope:** LinkedIn only. Naukri stays India-only. Company sites keep their own location words.
- **Geo IDs given by the user:** United Arab Emirates 104305776, Saudi Arabia 100459316.

## Round 28: Rating on the roles list (built)

- **New column "Rating"** on the roles list: 👍 Good and 👎 Poor buttons per row. The chosen one is highlighted.
- **Saves at once,** without reloading the page. Pressing the highlighted button again clears the rating.
- **Same saved rating** as the role page and the side panel. The eval and Langfuse are unchanged. Changing it in the panel updates the row.
- **Removed from the list:** the 👍/👎 mark beside the title, and the "Practice interview" link. Practice interview stays on the role page.
- **Open link** stays in the last column.

## Round 29: Closable notices (built)

- **Cross icon** on the Naukri notice and the new follow-up notice. Clicking it hides the notice at once and it never shows again.
- **Naukri notice:** closing covers that last run only. A later run that goes stale again shows a new notice.
- **Follow-up notice:** "N follow-ups due or overdue." with a "View roles" link to the Roles list filtered to Due today and Overdue.
  - Counts roles where Follow-up is needed and the date is today or earlier. Roles with no date are not counted.
  - Closing hides every role in it. It shows again only when a different role becomes due or overdue.
  - Closing hides the notice only. Row tags stay.
- **Where:** Roles and Summary only.
- **Saved** in the database (table `dismissed_notice`), so it holds after a reload or restart.

## Round 30: Rating look (built)

- **Chosen rating is clear at a glance:** Good is tinted green with a green border. Poor is tinted red with a red border. The other button fades to grey. With no rating, both show as neutral outlines.
- **Not colour alone:** the chosen emoji stays in full colour and the other goes grey.
- **Change or clear:** pressing the other button switches the rating. Pressing the chosen one again clears it. The role page and side panel keep a Clear button too.
- **Same look** on the list, the side panel and the role page, in light and dark mode.
- **Duplicates:** reviewed, no change for now. "Bangalore Urban" is not read as Bengaluru, so such pairs are not flagged. Left as is by decision.

## Round 31: Rating fixes (built)

- **List:** the rating buttons now carry the same look as the panel (the earlier change never reached the list, because the list form lacked the style class).
- **Panel:** the unchosen button is readable (dark text, light fill, softly faded). The Clear button is removed. Pressing the chosen button again clears the rating.
- **In sync:** a change on the list shows in the panel when it opens. A change in the panel updates the list row at once. Checked in a real browser: rate on the list, open the panel, switch, then clear.
- **Old CSS or JS:** static file links carry the file's change time, so a browser never shows an older copy.

## Round 32: Fit column merged into Score (built)

- **Fit column removed** from the Roles list, with its sort.
- **Score cell now shows:**
  - Excluded role: the exclusion tag, for example "Excluded: industry". With more than one reason it shows "+N", and hovering shows all reasons.
  - Excluded role that also has a saved score: the tag first, the score below it. This happens when a scored role later becomes excluded (for example by recency), or when you press Score this role on an excluded role. Automatic scoring after a scan skips excluded roles.
  - Eligible and scored: the score, as before.
  - Eligible and not scored: a dash. The word "Eligible" no longer shows on the list.
- **Unchanged:** the Fit filter in the filter bar, and the "Fit filter" line in the side panel (which still says Eligible or lists the reasons).
- **Sorting:** Score sorting works as before. Excluded roles with no score sort last. An old `sort=fit` link falls back to the default order.
- **Live updates:** the tag in the Score cell refreshes after a status save or a panel save, as the old Fit cell did.

## Round 33: Closable "Needs attention" on Summary (built)

- **One ✕ for the whole notice** (same behaviour as the other notices). The text is unchanged.
- **Failure identity:** a company site plus the time of its last run.
- **After closing:** the notice stays hidden, also after a reload or restart (saved in the database).
- **Shows again only when a site fails in a new run.** Then only the sites that failed in that new run are listed, with the right count. A site not re-run stays hidden. A fixed site is not listed.
- **Unchanged:** the "Needs attention" filter in the Company sites list, and the notice shows on Summary only.
