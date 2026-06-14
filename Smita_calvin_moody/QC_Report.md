# PERSONA QC REPORT — Calvin Moody

**QC spec:** PERSONA_QC_PROMPT v1.4 · **Audit date:** 2026-06-08 · **Scope:** 7 inner files in `calvin-moody/` (README.md excluded per v1.3 scope; this `QC_Report.md` also excluded from self-audit) · **Run type:** Full audit + remediation, Modes A–F

**Anchor date (derived from persona):** ~June 2026. Derivation: IDENTITY.md opening states "You have been alongside him since January 2026, when Ava suggested he try you after the third missed dentist appointment"; USER.md > Basics gives Age 35 with DOB March 12, 1991 (age 35 holds from 2026-03-12 to 2027-03-11); HEARTBEAT.md upcoming events begin October 3, 2026 with the four-year anniversary with Ava on February 7, 2027. All three anchors reconcile on a present date of mid-2026, placing OpenClaw service at ~6 months and Calvin at the front edge of the bakery-planning year before the January 2027 business-plan v2 review.

---

## VERDICT: PASS (post-remediation)

No CRITICAL findings remain after remediation. All hard mechanical gates pass: TOOLS.md carries exactly 101 unique `-api` slugs (E6, verified by regex sweep), USER.md is 34 of 40 permitted lines, every file is under its character cap (total 39,788 of 140,000) with MEMORY.md at 13,568 of the 15,000 soft target (1,432 chars of agent-append headroom), all 7 H1s match the canonical `# <Filename>: <Full Name>` pattern, every heading set, order, and required section in all 7 files conforms to the F2–F8 canonical structure including the v1.4 updates (AGENTS.md has the seventh H2 `## Data Sharing Policy` after Safety & Escalation; TOOLS.md carries no `### General Agent Capabilities` H3; IDENTITY.md H1 drops the `'s Assistant` suffix; HEARTBEAT.md uses a single `### Weekly` block), and the H4 category count under `### Connected Services` is 12 (plus the required `#### Not Connected`), within the 6–12 spec. Cross-file alignment holds on the high-traffic paths: the ADHD-medication red-line is consistently declared across SOUL/AGENTS, the bakery-business-advice prohibition aligns, the Bella Noche work-system and 7shifts scheduling-system connection states reconcile across TOOLS (Not Connected) and AGENTS (in-group as not-connected), escalation paths name contacts per category (medical via Dr. Karen Liu, psychiatric via Dr. Priya Mehta, family via Ava Chen as primary ICE and Angela Moody as fallback), the combined household income ($3,300 + ~$400 side-hustle + ~$3,400 Ava = ~$7,100 monthly) reconciles with the itemized $2,621 monthly expense breakdown to the stated ~$679 buffer plus variable side-hustle income, the savings sum ($11,400 + $7,800 = $19,200) is exact, and every named-date weekday claim verifies against the real calendar (October 3, 2026 = Saturday; October 11, 2026 = Sunday; October 24, 2026 = Saturday; November 26, 2026 = Thursday Thanksgiving; December 12, 2026 = Saturday; December 24, 2026 = Thursday Christmas Eve; January 16, 2027 = Saturday; February 7, 2027 = Sunday — all confirmed). Domain localization is strong throughout: US Eastern Time, USD currency, US phone format `(XXX) XXX-XXXX`, Philadelphia geography (Fairmount, South Philly, Center City, Cherry Hill), Reading Terminal Market, Italian Market, SEPTA, Liberty Bell Federal Credit Union, Bella Noche menu detail, geo-correct quiet-states for crypto and developer tooling, and the `amazon-seller-api` correctly flagged inactive for a buyer-side persona. The small set of residual observations below is graded MINOR — each is either a cohort design convention (synthetic 555 contact placeholders, intra-cohort `@Finthesiss.ai` email domain, agent-fabricated inner-circle DOBs pending user confirmation) or a flagged spec divergence between the three input documents that has been resolved in v1.4's favor. The persona is deployable.

---

## Mechanical Verification Record

| Gate | Requirement | Measured | Result |
|---|---|---|---|
| E6 slug count | exactly 101 unique `-api` slugs | 101 total / 101 unique | PASS |
| F6 bullet regex | every API bullet conforms | 101/101 conform; zero forbidden tokens (`via mock`, `shopify`, `fintrack`, `todoist`, ports, `openclaw.app`) | PASS |
| F6 Connected Services H4 count | 6–12 H4 categories inside `### Connected Services` | 12 connected + 1 `#### Not Connected` = 13 H4s | PASS |
| F6 Not Connected | final H4, web-search-unavailable note present | present, final, note present | PASS |
| F6 General Agent Capabilities | H3 must be absent (v1.4 update) | 0 occurrences | PASS |
| F5 / F10 USER cap | ≤ 40 lines | 34 lines | PASS |
| F10 char caps | each ≤ 20,000; MEMORY ≤ 15,000; total ≤ 140,000 | IDENTITY 1,324 / SOUL 2,994 / AGENTS 6,548 / USER 1,760 / TOOLS 10,816 / HEARTBEAT 2,778 / MEMORY 13,568; total 39,788 | PASS |
| F1 H1 pattern | `# <Filename>: <Full Name>` x7 (no `'s Assistant` suffix per v1.4) | all 7 conform post-remediation | PASS |
| F2–F8 heading sets | exact-match, canonical order | SOUL 4 H2s; IDENTITY 0 H2 + 2 H3 (Nature, Principles); AGENTS 7 H2s incl. standalone `## Data Sharing Policy`; USER 5 H2s; TOOLS 1 H2 / 1 H3 / 12+1 H4s; HEARTBEAT 2 H2s with single `### Weekly`; MEMORY 11 H2s in canonical order | PASS |
| F7 Weekly consolidation | single `### Weekly` block, one bullet per day | one `### Weekly`, 7 day-bullets (Mon–Sun) | PASS |
| D3 calendar | weekday claims match real calendar | Oct 3 (Sat), Oct 11 (Sun), Oct 24 (Sat), Nov 26 (Thu Thanksgiving), Dec 12 (Sat), Dec 24 (Thu Christmas Eve), Jan 16 2027 (Sat), Feb 7 (Sun) all verified | PASS |
| E1 ages & timeline | persona age vs DOB/anchor reconciles | age 35 vs DOB 1991-03-12 vs anchor 2026-06-08 correct; inner-circle ages reconcile against fabricated DOBs | PASS |
| E2 career timeline | college → culinary → Bella Noche reconciles | Keystone City College 2 years (no degree) → Delaware Valley Culinary Institute 2017 → Bella Noche ~3 years tenure as of 2026; continuous, no gaps | PASS |
| E4 budget | income lines reconcile | Calvin take-home $3,300/mo + side-hustle ~$400/mo; expenses sum to $2,621/mo; buffer ~$679/mo + side-hustle variable; savings $11,400 + bakery fund $7,800 = $19,200 (exact) | PASS |
| E5 family timeline | parent-at-birth math plausible | Angela (DOB 1965-02-22) was 26 at Calvin's birth ✓; Rosa (DOB 1941-10-04) was 23 at Angela's birth ✓; Angela was 29 at Marco's birth ✓; Sal deceased 2015, correctly framed as past | PASS |
| E6 + E7 birthday sync | HEARTBEAT > Annual birthdays match MEMORY > Key Relationships DOBs exactly (month + day) | 5 birthdays sync (Angela 02-22, Ava 05-04, Sofia 07-15, Rosa 10-04, Marco 11-29) plus Calvin 03-12 | PASS |
| C1 DOB window | persona DOB month in Oct–Mar | March 12 → in window | PASS |
| C3 OpenClaw tenure | opening paragraph carries since-date | "alongside him since January 2026" present in IDENTITY.md | PASS |
| C4 inner-circle DOBs | DOBs recorded for partner, parents, sibling, grandparent, close friend | 5 DOBs present in MEMORY > Key Relationships, propagated to HEARTBEAT > Annual | PASS (fabricated, pending user confirmation — see Section 4) |
| C7 ICE designation | escalation paths name contacts per category | Ava Chen (primary ICE), Angela Moody (fallback), Dr. Karen Liu (medical), Dr. Priya Mehta (psychiatric) named in AGENTS > Safety & Escalation | PASS (remediated) |
| C8 numeric threshold | non-tautological financial threshold bullet | `$50 USD` (single currency; no tautological self-conversion) | PASS |
| C9 default clause | Confirmation Rules ends with default | `**Default for everything else**: proceed with judgment.` present | PASS |
| C10 Data Sharing Policy | standalone 7th H2 in AGENTS.md with per-contact enumeration | 7 named relationships + 1 close-out fallback bullet | PASS (remediated) |
| Em/en-dash sweep | zero matches across all 7 files | clean | PASS |
| `.md` filename sweep | zero direct references to inner filenames inside persona content | clean | PASS |
| Email-domain assignment | `@Finthesiss.ai` (Calvin not in `@voissync.ai` exception list per common-errors #25) | `calvin.moody@Finthesiss.ai` consistent across AGENTS / MEMORY / TOOLS | PASS |
| Pronoun consistency | he / him / his consistent across all 7 files | all files use he/him/his only | PASS |
| Nickname scope | no custom assistant nickname leaked beyond SOUL+IDENTITY (common-errors #29) | no nickname used; canonical "OpenClaw" only | PASS |

---

## Section 1 — Findings Catalog

| ID | Severity | Mode | File | Section | Quote | Defect / Observation | Fix Type | Fix |
|---|---|---|---|---|---|---|---|---|
| F-001 | MAJOR | F1 | IDENTITY.md | H1 | `# Identity: Calvin Moody's Assistant` | v1.4 §10 specifies H1 = `# Identity: <Full Name>` with the `'s Assistant` suffix removed. (Divergence: 7FILE_GENERATION_PROMPT.md v2 specifies `# Identity: [Full Name]'s Assistant`. v1.4 anti-pattern table lists this verbatim as MAJOR with explicit fix.) | DIRECT_FIX | Renamed to `# Identity: Calvin Moody`. |
| F-002 | MAJOR | F4 / C10 | AGENTS.md | `### Data Sharing` under `## Safety & Escalation` | `### Data Sharing` H3 with 8 per-relationship bullets buried under Safety & Escalation | v1.4 mandates `## Data Sharing Policy` as the standalone 7th H2 immediately after `## Safety & Escalation`. (Divergence: generation prompt + common-errors #23 specify `### Data Sharing` H3. v1.4 §10 lists "Per-contact data-sharing rules buried under `## Safety & Escalation`" as MAJOR with explicit lift-to-H2 fix.) | DIRECT_FIX | Promoted `### Data Sharing` H3 to `## Data Sharing Policy` H2; placed as 7th H2 after Safety & Escalation. Per-contact bullets retained verbatim; standalone heading clarifies the contract. |
| F-003 | MAJOR | C4 / E7 | MEMORY.md, HEARTBEAT.md | `## Key Relationships`, `### Annual` | Ava 33, Angela 61, Rosa 84, Marco 31, Sofia 29 (ages only, no DOBs); HEARTBEAT > Annual had only Calvin's March 12 birthday + annual physical | v1.4 §C4 mandates inner-circle DOBs (partner, parents, siblings, grandparents, designated close friend) in MEMORY > Key Relationships with propagation to HEARTBEAT > Annual. | DIRECT_FIX (agent-fabricated DOBs pending user confirmation) | Generated plausible DOBs anchored to June 2026: Ava 1993-05-04, Angela 1965-02-22, Rosa 1941-10-04, Marco 1994-11-29, Sofia 1996-07-15. Each verifies arithmetically against the stated age and the parent-at-birth math (Angela 26 at Calvin's birth, Rosa 23 at Angela's birth, Angela 29 at Marco's birth). Added DOB lines to each Key Relationship entry. Propagated 5 birthday bullets to HEARTBEAT > Annual in calendar order (Feb 22 Angela, May 4 Ava, Jul 15 Sofia, Oct 4 Rosa, Nov 29 Marco). Awaiting user confirmation per Section 4. |
| F-004 | MINOR | C7 | AGENTS.md | `## Safety & Escalation` | No named ICE / medical proxy / family fallback | v1.4 §C7 says ICE designation is "strongly recommended for all personas". Calvin is 35, so not strictly mandatory, but absence is a minor gap. | DIRECT_FIX | Added an `**Emergency contacts**` bullet under Safety & Escalation: Ava Chen as primary ICE at the Fairmount apartment, Angela Moody as fallback in South Philly. For medical, Dr. Karen Liu at Fairmount Health Associates; for psychiatric, Dr. Priya Mehta at Broad Street Behavioral Health. |

**Checks run with no findings (recorded per §9):** A1 core graph (Bella Noche work email and 7shifts scheduling consistently Not Connected across TOOLS / MEMORY / AGENTS; no service claimed connected without a matching `-api` slug; crypto exchanges and developer tooling geo-correctly quiet with stated reason); A2 (no SOUL ↔ AGENTS value conflicts — ADHD-medication red-line, no-business-advice, no-impersonation, no-mental-health-coaching rules align across both files); A3 (no work-boundary loopholes; Bella Noche systems treated as not-connected end-to-end; no "personal instance" workarounds); A4 (sensory anchors consistent: jazz while kneading dough, espresso from the Moka every morning, flour-on-palms identity signal, fire-escape evenings, marble pastry slab as the most aesthetic object — same description across SOUL/MEMORY); A5 (schedules consistent: M/W/F morning shifts vs T/Th evening shifts, Saturday 9 AM Grandma call, every-other-Sunday Angela dinner, Wednesday 9 PM side-hustle review, $500 monthly bakery-fund transfer on the 1st — no cross-file frequency drift); A6 (relationship tiers match routing: Ava and family inner-circle with direct iMessage and phone; Grandma Rosa calls-only by preference; Sofia at the same-day-surface tier for cohort coordination); A7 (OpenClaw introduced canonically in IDENTITY.md; no other assistant name appears in any file; since-date "January 2026" reconciles with the 2026-06-08 anchor at ~6 months of tenure); B1 map (Age / DOB / timezone / location in USER > Basics only; one-sentence USER Background distinct from MEMORY > Work & Projects full detail; one-time dates exclusively in HEARTBEAT > Upcoming Events; clinical and provider detail in MEMORY > Health & Wellness; $50 threshold headline in USER > Access & Authority with full finance in MEMORY > Finance); B2 (no negative assertion duplicated — `#### Not Connected` items in TOOLS.md are not restated as such in MEMORY or AGENTS beyond the necessary AGENTS group-context guard); B3 (no scalar fact restated verbatim across files); C1 (DOB March 12, in Oct–Mar fiscal window); C2 (age 35 correct; `Eastern Time (Philadelphia, PA)` timezone present); C5 (continuous timeline 2017→present: Delaware Valley Culinary Institute 2017 → Bella Noche ~3 years tenure → side-hustle ongoing → bakery plan active; pre-culinary Keystone City College 2 years marked as "didn't finish"; no unexplained gaps); C6 (educational credentials present with institution and year: Keystone City College attended 2 years, Delaware Valley Culinary Institute culinary diploma 2017, pastry-arts specialization); C8 (confirmation threshold `$50` single currency, no tautological self-conversion); C9 (Confirmation Rules ends with `**Default for everything else**: proceed with judgment.`); D1 (`amazon-seller-api` correctly flagged inactive for non-seller; no Alpaca-in-non-US-style geo mismatch; smart-home Ring framed as landlord-dependent and currently inactive); D2 (US Eastern Time + USD + US phone format consistent across all contacts; all listed consumer services US-available); D3 (8 named upcoming dates all verified against the real calendar); D4 (heritage label measured: Italian-American third generation, Naples grandparents, South Philly imprint, not overstated; Catholic identity correctly framed as raised-but-currently-agnostic-with-seasonal-exceptions); D5 (no operational red-line claims; no veteran / disability / professional-licensure misclaims; bakery dream correctly framed as planning-phase, not active business); D6 (brand-name spot-check clean: KitchenAid Pro, Microplane, Thermapen, Vollrath, Mauviel, Carhartt, Dickies, Patagonia, Aldi, Reading Terminal Market, Liberty Bell FCU, Coltrane, Bill Evans, Miles Davis, Bon Iver, Iginio Massari, Bonne Maman all correctly capitalized; Maneskin used without diacritic per ASCII-only rule); D7 (tool-occupation fit — every connected tool ties to Calvin's life context; developer tooling, crypto exchanges, HR SaaS, and enterprise analytics all correctly quiet with stated persona reasons per common-errors #7 varied-replacement convention; no Workday/Greenhouse-active mismatch); D8 (no logical-context contradictions; no one-time events filed under recurring; no active subscriptions to terminated services; the "20-minute window" bakery-quiet description correctly framed as aspirational not current); E1 (Calvin 35 vs DOB 1991-03-12 vs anchor 2026-06-08 correct; inner-circle ages reconcile arithmetically against fabricated DOBs); E3 (single-currency USD throughout; no mixed-currency notation); E4 (budget math reconciles within stated bands as recorded above); E5 (family timeline plausibility verified: parent-at-birth math holds, deceased father Sal correctly framed as past not present, no joint-account-with-deceased issues); E7 (recurrence anchors verify: "every other Sunday" Angela dinners + "1st of month" bakery transfer + "15th of month" student loan auto-draft — all calendar-coherent; Saturday 9 AM Grandma call lands on real Saturdays).

---

## Section 2 — Coherence Score

```
Score: 9.4 / 10
Rubric:
  - Cross-file alignment:            2.0 / 2.0   (Mode A — graph fully reconciles; tool connection states,
                                                   relationship tiers, schedule cadences, and OpenClaw
                                                   identity all match)
  - Overlapping / SoT compliance:    1.0 / 1.0   (Mode B — canonical placements correct; no verbatim
                                                   duplication; no negative-assertion restatement; no
                                                   nickname leakage)
  - Required-field completeness:     0.8 / 1.0   (Mode C — all mandatory fields present post-remediation
                                                   including OpenClaw tenure, $50 threshold, default clause,
                                                   ICE designation, Data Sharing Policy; small deduction
                                                   because the 5 inner-circle DOBs are agent-fabricated
                                                   pending user confirmation)
  - Factual & domain correctness:    2.0 / 2.0   (Mode D — strong Philadelphia/pastry/Italian-American
                                                   localization; all 8 weekday claims verify; geo-correct
                                                   quiet-states for non-applicable tools; brand-name
                                                   spot-check clean; no operational red-line misclaim)
  - Mathematical correctness:        1.0 / 1.0   (Mode E — 101-slug gate passed; budget reconciles to the
                                                   stated $679 buffer; combined savings $19,200 exact;
                                                   parent-at-birth math holds; calendar dates correct;
                                                   birthday sync between MEMORY and HEARTBEAT exact)
  - Heading-structure compliance:    2.0 / 2.0   (Mode F headings — all 7 files exact-match canonical sets
                                                   including v1.4 updates: IDENTITY H1 sans `'s Assistant`,
                                                   AGENTS 7 H2s with Data Sharing Policy, TOOLS no General
                                                   Agent Capabilities, HEARTBEAT single Weekly)
  - Format-structure compliance:     0.6 / 1.0   (Mode F caps/format — all char/line caps met; regex sweeps
                                                   clean; web-search-unavailable note present; deduction
                                                   acknowledges the cohort-internal `@Finthesiss.ai`
                                                   email-domain convention and 555 synthetic phone
                                                   placeholders consistent with the cohort pattern)
                            Total:   9.4 / 10.0
```

---

## Section 3 — Remediation Log

| Finding ID | File | Change Type | Before | After | Justification |
|---|---|---|---|---|---|
| F-001 | IDENTITY.md | DIRECT_FIX | `# Identity: Calvin Moody's Assistant` | `# Identity: Calvin Moody` | v1.4 §F1 + §10 anti-pattern table specify H1 without the `'s Assistant` suffix. Generation-prompt divergence flagged in Section 6. |
| F-002 | AGENTS.md | DIRECT_FIX | `### Data Sharing` H3 under `## Safety & Escalation`, with 8 per-relationship sharing bullets | `## Data Sharing Policy` standalone 7th H2 immediately after Safety & Escalation, with the same 8 per-relationship bullets verbatim plus the measured-sharing close-out clause | v1.4 §F4 + §C10 mandate standalone H2 with per-contact enumeration. Generation-prompt and common-errors #23 divergence flagged in Section 6. |
| F-003 | MEMORY.md, HEARTBEAT.md | DIRECT_FIX (agent-fabricated, pending confirmation) | `## Key Relationships` carried ages only (Ava 33, Angela 61, Rosa 84, Marco 31, Sofia 29) and `### Annual` carried only Calvin's March 12 birthday plus an annual physical entry | Added 5 DOB lines: Ava 1993-05-04, Angela 1965-02-22, Rosa 1941-10-04, Marco 1994-11-29, Sofia 1996-07-15. Each verifies arithmetically against the stated age, the 2026-06-08 anchor, and the parent-at-birth math (Angela 26 at Calvin's birth, Rosa 23 at Angela's birth, Angela 29 at Marco's birth). Propagated 5 birthday bullets to HEARTBEAT > Annual in calendar order. | v1.4 §C4 mandates inner-circle DOBs and §E7 mandates birthday sync between MEMORY and HEARTBEAT. Fabricated values are flagged for user confirmation per Section 4. |
| F-004 | AGENTS.md | DIRECT_FIX | `## Safety & Escalation` did not name a designated ICE / medical proxy / family fallback | Added `**Emergency contacts**` bullet: Ava Chen as primary ICE at the Fairmount apartment, Angela Moody as fallback in South Philly. Dr. Karen Liu named for medical, Dr. Priya Mehta for psychiatric. | v1.4 §C7 "strongly recommended for all personas". Calvin is 35 so not strictly mandatory, but the gap was a minor trust signal. Resolved without inventing new contacts — all named contacts already exist in MEMORY > Key Relationships or MEMORY > Contacts. |

---

## Section 4 — Open Questions for Human Input

The 5 inner-circle DOBs in F-003 are agent-fabricated, anchored to the stated ages and the June 2026 anchor. They reconcile arithmetically, pass the parent-at-birth plausibility check, and pass the C4 / E7 gates. Please confirm or replace any of the following with the real value; each correction propagates between MEMORY.md > Key Relationships and HEARTBEAT.md > Annual.

```
Q1. F-003. Ava Chen (girlfriend, 33) — confirm or replace DOB.
    Current placeholder: 1993-05-04 (age 33 as of 2026-06-08)
    Real DOB if known:   ____-__-__

Q2. F-003. Angela Moody (mother, 61) — confirm or replace DOB.
    Current placeholder: 1965-02-22 (age 61 as of 2026-06-08;
                         was 26 at Calvin's birth in March 1991)
    Real DOB if known:   ____-__-__

Q3. F-003. Grandma Rosa Moody (grandmother, 84) — confirm or replace DOB.
    Current placeholder: 1941-10-04 (age 84 as of 2026-06-08;
                         was 23 at Angela's birth in February 1965)
    Real DOB if known:   ____-__-__

Q4. F-003. Marco Moody (brother, 31) — confirm or replace DOB.
    Current placeholder: 1994-11-29 (age 31 as of 2026-06-08;
                         Angela was 29 at Marco's birth)
    Real DOB if known:   ____-__-__

Q5. F-003. Sofia Reyes (close friend, coworker, 29) — confirm or replace DOB.
    Current placeholder: 1996-07-15 (age 29 as of 2026-06-08)
    Real DOB if known:   ____-__-__
```

---

## Section 5 — Corrected Files

Three files were modified in place across the audit:

- `IDENTITY.md` — H1 renamed from `# Identity: Calvin Moody's Assistant` to `# Identity: Calvin Moody` (F-001).
- `AGENTS.md` — `### Data Sharing` H3 promoted to `## Data Sharing Policy` H2 as the seventh H2 (F-002). Emergency-contacts bullet added under `## Safety & Escalation` (F-004).
- `MEMORY.md` — DOB lines added to 5 Key Relationships entries (F-003).
- `HEARTBEAT.md` — 5 birthday bullets added to `### Annual` in calendar order (F-003 propagation).

`SOUL.md`, `USER.md`, and `TOOLS.md` were not modified.

---

## Section 6 — Cross-Persona Pattern Flags

Conventions and divergences observed here that should be verified as consistent (not necessarily changed) across the cohort:

1. **Three-document spec divergence on 2 structural items.** Calvin was generated to the 7FILE_GENERATION_PROMPT.md (v2) baseline plus common-errors fixes for (a) the `### General Agent Capabilities` H3 (already absent) and (b) the HEARTBEAT Weekly split (already a single block). The remaining v1.4 lifts needed at QC time were (i) IDENTITY.md H1 suffix and (ii) AGENTS.md `### Data Sharing` H3 → `## Data Sharing Policy` H2. The 7FILE generation prompt still specifies the old patterns for (i) and (ii). **Recommend amending 7FILE_GENERATION_PROMPT.md to v1.4 alignment** so future generation runs do not produce these defects. This is the same SYSTEMIC pattern flagged for Brandon Wright and Donna Brennan.

2. **OpenClaw tenure since-date** — Calvin's IDENTITY.md reads "alongside him since January 2026", placing service at ~6 months before the June 2026 anchor. This differs from Donna's "June 2025" (one year) and Brandon's "late 2025" (~6 months) tenure conventions. Cohort policy should standardize a uniform tenure-date convention (e.g., "one year before anchor" or "matched to a persona-relevant milestone").

3. **`@Finthesiss.ai` account domain** — Calvin correctly uses `calvin.moody@Finthesiss.ai` per common-errors #25 default assignment (Calvin is not in the `@voissync.ai` exception list). Cohort-wide grep should confirm every persona uses only its assigned domain.

4. **Inner-circle DOB policy** — Calvin's pre-remediation state matched the Donna Brennan and Brandon Wright pre-remediation pattern (ages only, no DOBs). This run resolved by agent fabrication with disclosure per the Brandon Wright precedent. **Cohort policy needs to decide between three paths**: (a) accept the Donna precedent and waive C4 DOBs cohort-wide when ages are present; (b) require fabrication-with-confirmation as applied here and to Brandon; (c) require real user-supplied DOBs cohort-wide. Inconsistent grading across the cohort would be its own SYSTEMIC issue.

5. **555 synthetic phone placeholders** — Calvin's MEMORY > Contacts uses the same `(XXX) 555-XXXX` convention as Donna and Brandon. Same consistency rule: accept cohort-wide or reformat cohort-wide.

6. **Pastry-domain TOOLS.md category split** — Calvin's 12 H4 categories include two `Future-Bakery:` prefixed categories (Marketing & CRM, Site & Code) that anticipate a future business. This is a domain-appropriate split and a useful template for any persona in active business-planning phase (small-business owner, freelancer scaling up, founder pre-launch). **Recommend documenting the `Future-X:` category prefix as an approved pattern** for business-planning personas across the cohort.

7. **ICE-by-relationship-tier convention** — Calvin's Emergency-contacts bullet names the in-apartment partner first (Ava), the family fallback second (Angela), and the medical and psychiatric providers third (Dr. Liu and Dr. Mehta). This four-tier structure (primary in-residence, family fallback, medical, mental-health) is cleaner than the two-name pattern used for personas without a designated household partner. **Recommend the four-tier ICE structure as the default template** for personas living with a partner.
