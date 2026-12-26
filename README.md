# IPO Pattern Research Implementation Plan

## Document status

This document is the canonical product and implementation-planning specification for the **Historical IPO Pattern Research Platform with Live Contextual Pattern Matching**.

It reconciles the useful requirements from `plan.md`, `brainstrome.md`, and the earlier pasted specifications. Where those documents conflict, this document's latest direction takes precedence.

This is a planning document only. It does not authorize application implementation, automated trading, order placement, or a predictive trading system.

---

## 1. Executive summary

The product helps a human researcher discover, explain, preserve, and compare IPO listing-day behavior.

The platform supports:

1. Complete historical IPO-session research.
2. Manual grouping of IPOs with similar visible behavior.
3. AI-assisted discussion of selected historical groups.
4. AI-assisted discovery of candidate historical groups.
5. A human-approved, versioned pattern library.
6. Live IPO analysis using only information available at the observation cutoff.
7. Visual and criterion-based matching against approved historical patterns.
8. Evidence-based presentation of historical outcomes, differences, limitations, and data quality.
9. Interactive discussion when no suitable historical pattern exists.

The initial product is **visual-first and qualitative**. Charts are the main research interface. Available underlying data is used to verify observations and preserve factual evidence.

The system is not an autonomous prediction or trading bot. It does not generate buy/sell instructions, executable strategies, or unsupported probability forecasts.

Numerical similarity scoring, detailed statistical outcome classification, volatility normalization, and advanced quantitative validation are deferred to a later research phase.

## 2. Product objectives

The system shall help the user:

- Study complete historical IPO sessions on NSE.
- Compare IPO charts and manually form exploratory groups.
- Ask AI to identify common characteristics, differences, exceptions, and research questions across a selected group.
- Ask the system to suggest possible recurring groups for human review.
- Approve, revise, rename, reject, weaken, or retire pattern definitions.
- Preserve each pattern's examples, counterexamples, evidence, limitations, and versions.
- Analyze a newly listed IPO at a 10:15 IST cutoff.
- Compare the live IPO with approved pattern-recognition criteria.
- Explain exact matches, partial matches, contradictions, and insufficient evidence.
- Show what happened to comparable historical IPOs after the recognition window.
- Discuss unusual IPOs without forcing them into a predefined pattern.
- Make the final market interpretation independently.

## 3. Explicit non-goals

The initial product will not:

- Place or simulate trades.
- Recommend buy, sell, entry, exit, position size, or stop-loss actions.
- Produce autonomous predictions.
- Present empirical frequencies as calibrated probabilities.
- Generate AI percentages without deterministic historical calculations.
- Automatically approve patterns.
- Force an IPO into the closest available category.
- Use future live data during a historical match.
- Treat a chart pixel as authoritative numerical evidence.
- Introduce ML, clustering, or numerical similarity merely to make the product appear sophisticated.

## 4. Authoritative terminology

| Approved term | Meaning |
|---|---|
| Historical behavior | What occurred during a completed historical listing session |
| Early recognition features | Features available by a defined live observation cutoff |
| Subsequent outcomes | What occurred after the recognition window |
| Candidate group | An exploratory grouping not yet approved as a pattern |
| Proposed pattern | A reviewed candidate with a draft definition |
| Approved pattern | A human-approved, versioned pattern definition |
| Match | Compatibility with approved early recognition criteria |
| Historical frequency | A deterministic count and proportion from historical cases |
| Live snapshot | Immutable evidence captured for a prospective live analysis |
| Retrospective reconstruction | Historical analysis created after later information was available |
| Uncertainty | Missing, weak, conflicting, or non-applicable evidence |

Avoid using "prediction," "forecast confidence," or "strategy approval" in the MVP.

---

## 5. Core design principles

1. **Visual-first:** charts are the principal interface for research.
2. **Evidence-backed:** underlying data verifies factual observations.
3. **Human-approved:** AI proposals never become permanent patterns automatically.
4. **Cutoff-safe:** live matching receives only pre-cutoff information.
5. **Three-layer separation:** complete-session behavior, early recognition, and later outcomes remain distinct.
6. **No forced assignment:** uncertainty and no suitable match are valid results.
7. **Explainable:** every association identifies matches, differences, missing evidence, and sources.
8. **Versioned:** pattern definitions, prompts, models, analyses, and outcome rules remain reproducible.
9. **Simple MVP:** qualitative comparison and human judgment precede quantitative modeling.
10. **Research integrity:** provenance, exclusions, denominators, and retrospective status are always visible.

---

## 6. Research scope and market data

### 6.1 Exchange scope

The MVP is NSE-only. BSE observations are out of scope.

Store the exchange explicitly as `NSE`, but do not design aggregate statistics around dual-exchange deduplication. BSE support may be considered only as a future change request.

### 6.2 IPO fundamentals

Where available and licensed for use, store:

- IPO name and stable internal identity
- NSE symbol/instrument identity
- Issue price and price band
- Issue size
- Mainboard/segment classification
- Listing date
- Final subscription information by QIB, NII, and retail categories
- Listing price
- Listing premium or discount
- Other relevant disclosed characteristics
- Source and source-availability timestamp
- Verification and completeness status

Subscription and fundamental fields are contextual evidence. They are not assumed to improve pattern matching.

### 6.3 Special pre-open session

The special pre-open process shall be modeled as configurable, versioned NSE session rules.

Commonly relevant stages are:

- 9:00–9:45: order collection
- 9:45–9:55: matching and confirmation
- 9:55–10:00: buffer
- 10:00: regular market begins

These times must not be permanently hardcoded without the applicable NSE rule/circular version.

Where data is actually available:

- Indicative equilibrium price snapshots
- Indicative executable quantity
- Cumulative buy and sell quantities
- Imbalance
- Indicative-price changes
- Final discovered opening price
- Listing premium or discount
- Timestamp and source

Indicative pre-open values, final discovered opening price, and regular-market trades must remain separate.

Historical pre-open snapshots may be unavailable. Support:

- Automated import where verified
- Manual import from a verifiable source
- Explicit `missing`, `partial`, or `unverified` states

Never infer unavailable pre-open data or silently fill gaps.

### 6.4 Regular-market data

Capture:

- One-minute OHLCV for the first 15 completed candles from 10:00–10:15 IST
- Full listing-session one-minute OHLCV where available for historical research
- Accurate interval timestamps
- Exchange, instrument identifier, and source
- Data-quality and completeness status

Use an explicit candle interval convention, recommended as half-open intervals:

- `[10:00:00, 10:01:00)`
- …
- `[10:14:00, 10:15:00)`

The 10:15 reference is the close of the last completed candle ending at 10:15 IST. If that candle is absent, the live snapshot must carry a warning and may be marked unscorable for affected analysis.

Never manufacture missing candles or values.

### 6.5 Visualizations

Use standardized charts with:

- Consistent colors and layout
- Explicit IST timestamps
- Volume visible where available
- Pre-open annotations where data exists
- Visible source and data-quality warning
- Separate first-15-minute, full-session, and retrospective views

Chart images support human and AI interpretation. Underlying data remains the authority for exact values and timestamps.

### 6.6 Upstox provider decision

Upstox is the intended provider, subject to a provider-coverage validation before architecture or ingestion depends on any capability.

Official Upstox documentation currently confirms:

- NSE equity instrument examples.
- Intraday candle intervals including 1 minute.
- Historical candle intervals including 1 minute.
- Historical minute/hour data availability from January 2022.
- Current IPO metadata endpoints.

References reviewed:

- [Upstox Intraday Candle Data V3 examples](https://upstox.com/developer/api-documentation/example-code/historical-data/v3/intra-day-candle-data)
- [Upstox Historical Candle Data V3 examples](https://upstox.com/developer/api-documentation/example-code/historical-data/v3/historical-candle-data)
- [Enhanced Historical Candle Data APIs V3 announcement](https://upstox.com/developer/api-documentation/announcements/enhanced-historical-candle-data-apis-v3)
- [Upstox IPO API announcement](https://upstox.com/developer/api-documentation/announcements/ipo-api)
- [Upstox NSE pre-open announcement](https://upstox.com/developer/api-documentation/announcements/nse-pre-open-session)

The official materials reviewed do not establish complete historical IPO special-pre-open snapshot retention, including cumulative demand and indicative-price changes.

Therefore:

- Upstox is suitable to evaluate for one-minute NSE historical and current-day candles.
- Upstox IPO metadata coverage must be checked against the required fields.
- Historical IPO special-pre-open coverage must not be assumed.
- Live capture must be tested separately from historical retrieval.
- Manual or alternate-source import is required if Upstox lacks verified pre-open detail.
- Provider licensing, redistribution, image-generation, retention, and historical access limits must be checked before implementation.

Provider validation is a Sprint 1 dependency, not a delayed implementation assumption.

---

## 7. The mandatory three-layer pattern model

Every approved or proposed pattern must distinguish:

### Layer 1 — Historical full-session behavior

What actually happened during completed listing sessions, potentially including:

- Morning high formation
- Afternoon volume change
- Gradual decline
- Late recovery
- Failed continuation
- Closing behavior

This layer describes completed historical cases. It must not be used as live recognition evidence if unavailable at the cutoff.

### Layer 2 — Early recognition characteristics

What was observable at a defined cutoff, such as:

- Pre-open premium or discount, when available
- Indicative-price behavior
- Discovered opening price
- First-candle behavior
- Early volume
- Initial momentum
- Rejection, recovery, pullback, or compression
- Observable 10:00–10:15 structure

Only this layer may determine whether a live IPO matches an approved pattern.

### Layer 3 — Subsequent historical outcomes

What occurred after the recognition window, such as:

- Behavior from 10:15–10:45
- Behavior from 10:15–11:15
- Remaining-session behavior from 10:15 to close

Layer 3 is descriptive historical evidence. It is never supplied to live matching as an input.

---

## 8. Historical pattern discovery

## 8.1 Manual discovery

The user shall be able to:

1. Select any historical IPOs.
2. Create an exploratory group without a minimum-size restriction.
3. Name and annotate the group.
4. View member charts side by side.
5. Ask AI to compare selected cases.
6. Review shared characteristics, differences, exceptions, and possible interpretations.
7. Add counterexamples.
8. Draft a pattern definition.
9. Revise, reject, or submit the draft for approval.

A small group remains visibly exploratory and must not be described as broadly established behavior.

## 8.2 AI-assisted independent discovery

The system may:

- Extract deterministic descriptive features.
- Find candidate groups using simple similarity or clustering methods in a later phase.
- Ask AI to interpret candidate visual behavior.
- Present member examples and counterexamples.
- Propose a draft description and possible recognition characteristics.

No candidate becomes an approved pattern automatically.

Candidate statuses:

- Exploratory cluster
- Candidate group
- Proposed pattern
- Approved pattern
- Rejected hypothesis
- Retired pattern

## 8.3 Pattern approval workflow

```text
EXPLORATORY
  → PROPOSED
  → HUMAN_REVIEW
  → APPROVED or REJECTED
  → later: WEAKENING / REVISED / RETIRED
```

Pattern approval requires human review of:

- Meaning and name
- Layer 1 behavioral characteristics
- Layer 2 recognition characteristics
- Layer 3 outcome characteristics
- Inclusion criteria
- Exclusion criteria
- Examples and counterexamples
- Data completeness and limitations
- Historical date range and context

A definition change creates a new pattern version. Existing live snapshots continue to reference the version originally used.

---

## 9. Pattern library

Each pattern record contains:

- Stable pattern ID
- Name and description
- Version
- Status
- Creation, revision, approval, and retirement history
- Recognition cutoff/window
- Early recognition criteria
- Full-session behavioral description
- Subsequent outcome characteristics
- Supporting historical IPOs
- Counterexamples
- Pattern author and reviewer
- Data-coverage summary
- Known limitations
- Relevant visual examples
- Associated AI and human notes

Status examples:

- Exploratory
- Proposed
- Approved
- Weakening
- Rejected
- Retired

There are no arbitrary minimum approval thresholds in the MVP. A human reviewer may approve a narrow exploratory or case-specific pattern, but the interface must clearly expose its small sample and limited evidence.

---

## 10. IPO-level explainability and evidence

Every IPO-pattern association shall show:

- IPO and NSE listing
- Pattern name and version
- Association state
- Recognition cutoff
- Each criterion assessed
- Current IPO observation or value
- Pattern description/reference behavior
- Assessment: match, partial match, difference, contradiction, missing, or not applicable
- Relevant timestamps and chart region
- Supporting historical examples
- Data source and quality status

Recommended evidence view:

| Characteristic | Live IPO | Pattern reference | Assessment |
|---|---|---|---|
| Pre-open premium | Actual value | Historical behavior | Match/Difference/Unavailable |
| Opening behavior | Actual observation | Recognition criterion | Match/Difference |
| Early volume | Verified observation | Reference behavior | Match/Difference |
| Momentum | Verified observation | Recognition criterion | Match/Difference |

Every statement should be classified as:

- Directly observed fact
- Deterministically calculated feature
- Historical frequency
- AI interpretation
- Human observation

## 10.1 Uncertainty model

Uncertainty is a valid result.

Possible association states:

- Strong match
- Partial match
- Exploratory association
- Contradictory evidence
- No suitable match
- Insufficient data

Do not generate an arbitrary confidence percentage.

The explanation must identify:

- Missing evidence
- Conflicting evidence
- Differences outside the approved description
- Data-quality limitations
- Why the case is or is not relevant

---

## 11. Live IPO analysis workflow

The live workflow is:

1. Identify the NSE IPO.
2. Load fundamentals available at that time.
3. Capture available pre-open observations.
4. Record the discovered opening price when available.
5. Capture completed 10:00–10:15 one-minute candles.
6. Generate a standardized 10:15 chart.
7. Extract only simple, explainable cutoff-safe observations and facts.
8. Compare the IPO against approved pattern-recognition criteria.
9. Show strong, partial, contradictory, and excluded matches.
10. If no suitable pattern exists, enter interactive research discussion.
11. Show historical outcome evidence for relevant cases, when available.
12. Allow human notes and review.
13. Lock the live snapshot by the 10:20 IST target.

### 11.1 Observation cutoff and lock

The information cutoff is **10:15 IST**.

No information after this cutoff may enter:

- Live evidence extraction
- Pattern matching
- AI interpretation
- Displayed historical-match report
- Human review used for the original match

The target lock time is **10:20 IST**. Delays in human review after 10:20 must be recorded and the snapshot labeled accordingly. The lock timestamp does not move the analysis cutoff.

If the snapshot cannot be locked until after 10:20, it remains a valid qualitative record only with a visible timing warning; it must never gain access to post-10:15 information.

### 11.2 Prospective versus retrospective records

Each live analysis must be visibly labeled:

- `PROSPECTIVE_LIVE_CAPTURE`: inputs captured and locked as the session developed
- `RETROSPECTIVE_RECONSTRUCTION`: created after later data existed
- `INCOMPLETE_PROSPECTIVE_CAPTURE`: part of the required workflow was delayed or unavailable

A retrospective reconstruction must never be presented as a genuine prospective match.

### 11.3 Snapshot lifecycle

```text
LIVE_DRAFT
→ HUMAN_REVIEW
→ LIVE_SNAPSHOT_LOCKED
→ OUTCOMES_LATER_AVAILABLE
→ OPTIONAL_RETROSPECTIVE_REVIEW
```

The locked snapshot preserves:

- Snapshot ID and IPO
- Analysis cutoff
- Creation and lock timestamps
- Fundamentals and their availability timestamps
- Pre-open observations
- Discovered opening price
- First-15-minute OHLCV references
- Standard chart and version
- Extracted facts/features and feature-version
- Pattern-library version
- Pattern versions considered
- Match criteria and results
- Displayed historical examples and counts
- AI observations and prompt/model version
- Human edits and decisions
- Data-quality warnings
- Source and integrity references
- Prospective/retrospective status

Future data must not update these fields. Corrections are separate audit events referencing the original snapshot.

---

## 12. Historical matching

## 12.1 MVP matching method

The MVP uses:

- Visual comparison
- Explicit, human-readable criterion comparison
- Human review
- AI-assisted explanation

It does not use arbitrary numerical similarity scores.

Matching can return multiple compatible patterns and must show:

- Matching criteria
- Unmet criteria
- Contradictions
- Missing information
- Material historical-context differences
- Pattern version
- Relevant examples and exceptions

There is no arbitrary minimum threshold in the MVP. A pattern can define explicit qualitative or factual recognition criteria, but the product must not force numerical cutoffs merely to automate a match.

If no criteria can be assessed reliably, return `INSUFFICIENT_DATA`, not a weak category.

## 12.2 Market and sector context

Display relevant market or sector context when available, such as:

- Nifty 50 movement
- Relevant sector behavior
- Trading conditions or unusual market events

Context is optional in initial matching. It must not become a mandatory criterion unless a reviewed pattern version explicitly includes it.

The UI must distinguish pattern evidence from contextual context.

## 12.3 Future quantitative matching

Numerical similarity scoring, automated clustering, statistical distance metrics, and advanced validation are postponed to a later quantitative phase.

Before adding them, the project must demonstrate:

- A stable and sufficiently complete data foundation
- Useful visual and criterion-based matching
- Versioned pattern definitions
- A clear problem that numerical similarity would solve
- Human-interpretable contribution beyond the MVP

---

## 13. Interactive discussion for no match or partial match

No-match discussion is a first-class workflow, not only a chat widget.

When no pattern is sufficiently relevant:

1. State that no suitable approved pattern was found.
2. List the patterns examined.
3. Explain why they were unsuitable.
4. Identify missing and contradictory evidence.
5. Display unusual or unexplained live observations.
6. Suggest related historical exceptions, not weak matches disguised as confirmations.
7. Ask focused questions only where user context could clarify interpretation.
8. Explore whether the case could be:
   - A new pattern
   - A variation of an existing pattern
   - A combination of behaviors
   - A data-limited or uncertain case
9. Let the user save notes.
10. Optionally create an exploratory pattern draft for later review.

AI must not:

- Invent missing market information
- Present speculation as fact
- Automatically approve a pattern
- Convert a conversation into a historical frequency
- Change the locked original snapshot

Discussion records must be versioned and linked to the snapshot without mutating its original match result.

---

## 14. Historical outcome intelligence

The system stores completed historical outcomes so users can study what followed comparable IPO behavior.

### 14.1 MVP outcome reporting

The MVP may show:

- Later-session chart visualization
- Human-reviewed qualitative outcome observations
- 30-minute, 60-minute, and remaining-session contexts
- Manually or simply defined outcome descriptions

Detailed statistical categorization and thresholds are deferred.

When a deterministic count is available, display:

- Numerator and denominator
- Number of usable cases
- Missing and excluded cases
- Date range
- Data coverage
- Definition version

Example:

> Among 20 comparable historical IPOs with usable data, 12/20 displayed the described continuation behavior. This is an empirical historical count, not a calibrated forecast probability.

If fewer or unclear data points exist, say so rather than constructing a threshold or percentage that overstates the evidence.

### 14.2 Later quantitative outcome phase

Later work may define:

- Directional outcomes
- Reversal and continuation
- Range behavior
- Volatility
- Breakout/failure paths
- Price-path measures
- Thresholds and neutral bands

These definitions must be:

- Explicit
- Configurable
- Versioned
- Tested for sensitivity
- Applied to full historical observations
- Independent for each horizon

Do not implement them as a hidden prerequisite of the visual MVP.

---

## 15. AI and deterministic responsibilities

## 15.1 Deterministic/data layer

Responsible for:

- Ingestion and validation
- Source and availability timestamps
- OHLCV completeness
- Candle interval calculations
- Factual extraction
- Version and integrity references
- Historical counts and denominators where required
- Snapshot freezing
- Access separation between live inputs and future outcomes

## 15.2 AI layer

Responsible for:

- Visual chart description
- Explaining a manually selected group
- Identifying common themes and exceptions
- Comparing a live chart with approved descriptions
- Drafting evidence narratives
- Highlighting missing or contradictory information
- Facilitating no-match discussion
- Suggesting an exploratory pattern hypothesis

AI must not:

- Invent market values
- Invent historical denominators
- Produce an unsupported statistical percentage
- Convert visual resemblance into a probability
- Approve pattern definitions
- Access post-cutoff live outcomes
- Rewrite locked snapshots

## 15.3 Human layer

Responsible for:

- Selecting and reviewing groups
- Defining pattern meaning
- Approving, revising, rejecting, and retiring patterns
- Validating AI interpretation
- Adding research notes
- Deciding which evidence is useful
- Making every final market interpretation or decision

---

## 16. Data design

## 16.1 Core entities

1. `ipo`
2. `nse_listing`
3. `ipo_fundamental_snapshot`
4. `pre_open_observation`
5. `market_candle`
6. `data_import`
7. `data_quality_report`
8. `chart_artifact`
9. `historical_session`
10. `derived_fact_set`
11. `research_group`
12. `research_note`
13. `discovery_candidate`
14. `pattern`
15. `pattern_version`
16. `pattern_criterion`
17. `pattern_association`
18. `live_analysis_snapshot`
19. `match_evaluation`
20. `discussion`
21. `historical_outcome`
22. `retrospective_review`
23. `analysis_version`
24. `audit_event`

## 16.2 Important separations

Store separately:

- Raw data
- Calculated facts
- AI-generated interpretations
- Human observations
- Approved pattern definitions
- Historical memberships
- Live match snapshots
- Later outcome data

This separation is required to investigate disagreement and prevent silent mutation.

## 16.3 Provenance fields

Every externally sourced record should carry:

- Provider
- Source URL/reference where permitted
- Retrieval timestamp
- Source record timestamp
- Source/API version
- Original unit and timezone
- Raw-record reference or hash
- Completeness/verification status
- Licensing/retention restriction where applicable

## 16.4 Versioning

The following are versioned:

- Pattern definitions
- Criteria
- Chart templates
- AI prompts
- AI model identifiers
- Feature/calc definitions
- Outcome descriptions
- Snapshot analyses
- Manual review notes

An AI rerun never overwrites an earlier analysis. A new model or prompt run creates a new `analysis_version` linked to the same underlying inputs.

## 16.5 Retention

Retain core research records long-term, including:

- Raw references and licensed market data where permitted
- Fundamentals and pre-open evidence
- Pattern versions
- Live snapshots
- Human notes and approval history
- AI analysis versions
- Outcome and retrospective records
- Audit events

Long-term retention is subject to:

- Upstox/provider licensing
- Exchange/data licensing
- Storage capacity and cost
- Privacy/security requirements

If raw provider records cannot legally or technically be retained, preserve permitted metadata, source references, hashes, and an explanation of the deletion/expiry constraint.

---

## 17. Technical architecture

Use a modular application, not an unnecessary microservice architecture.

```text
┌──────────────────────────────────────────┐
│ Visual Research UI                       │
│ Explorer, grouping, charts, discussion   │
└─────────────────────┬────────────────────┘
                      ↓
┌──────────────────────────────────────────┐
│ Research Application Services            │
│ IPO, groups, patterns, matching, review  │
└─────────┬──────────────┬─────────────────┘
          ↓              ↓
┌─────────────────┐  ┌──────────────────────┐
│ Deterministic   │  │ AI Analysis Gateway  │
│ Data/Fact Layer │  │ Prompts, models, logs│
└─────────┬───────┘  └──────────┬───────────┘
          ↓                     ↓
┌──────────────────────────────────────────┐
│ Versioned Research Database and Artifacts│
│ Raw refs, facts, charts, patterns, audits │
└──────────────────────────────────────────┘
```

## 17.1 Main modules

- IPO research explorer
- Data import and quality module
- Chart generation
- Manual grouping workspace
- Historical comparison workspace
- AI analysis gateway
- Pattern review and library
- Live snapshot and matching
- Explainability/no-match discussion
- Historical outcome display
- Version and audit service

## 17.2 Module boundaries

The AI layer must receive a deliberately constructed context object, not unrestricted database access.

Live matching requests must contain a frozen, cutoff-safe snapshot. They must not contain future-data IDs or unrestricted access to the live IPO record.

Numerical counts and exact factual values should be generated outside the LLM and supplied into the final explanation.

## 17.3 API boundaries

Likely internal API groups:

- `/ipos`
- `/imports`
- `/sessions`
- `/pre-open`
- `/charts`
- `/groups`
- `/patterns`
- `/pattern-versions`
- `/live-snapshots`
- `/matches`
- `/discussions`
- `/outcomes`
- `/analyses`
- `/audit-events`

Final API shapes are implementation details and must be designed with the existing stack.

---

## 18. Validation and testing strategy

## 18.1 Data validation

- NSE instrument identity
- Listing date and source
- Timestamp ordering
- Duplicate candles
- Missing intervals
- OHLC ranges
- Volume validity
- Candle completion
- Pre-open phase/source consistency
- Source and import metadata

## 18.2 Leakage tests

Required tests:

- A live match cannot read candles after 10:15.
- A live match cannot read same-day closing/high/low fields.
- A pattern lookup exposes only recognition criteria during live evaluation.
- Historical outcomes are queried only after the match snapshot is locked.
- Snapshot hash/reference changes are detected.
- Retrospective analyses cannot be displayed as prospective captures.

## 18.3 Explainability tests

- Every association has criterion-level evidence.
- Every factual AI statement references data or is labeled interpretation.
- No-match results state why existing patterns were unsuitable.
- Missing data produces an uncertainty state.
- A numerical value and chart observation contradiction is surfaced.

## 18.4 Versioning tests

- Pattern definition changes do not alter old snapshots.
- Model/prompt reruns create new analysis versions.
- Historical membership remains linked to the applicable pattern version.
- Retired or rejected patterns are not silently used as approved live matches.

## 18.5 Historical research validation

- Manual groups preserve support and counterexamples.
- AI candidate groups remain exploratory until human review.
- Historical counts reconcile with their denominators.
- Exclusions and missing cases are visible.
- Later/unseen IPO review is used before any claim of repeatability.

## 18.6 AI testing

Use a fixed historical chart and data test set to measure:

- Invented observations
- Missed timestamps
- Unsupported volume statements
- Sensitivity to chart style
- Consistency across repeated runs
- Proper use of the evidence schema
- Correct uncertainty/no-match behavior

---

## 19. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Post-cutoff leakage | Immutable snapshot and cutoff-scoped input contract |
| Human hindsight | Prospective/retrospective labels and locked evidence |
| AI visual hallucination | Raw-data verification, references, and uncertainty |
| Historical post-hoc storytelling | Counterexamples, controls, and versioned definitions |
| Weak forced match | No-match and partial-match states |
| Pattern fragmentation | Distinguish exploratory groups from approved patterns |
| Small samples | Always show denominator and limitations |
| Selection bias | Preserve inclusion rules and counterexamples |
| Multiple-comparison bias | Keep AI discovery exploratory until later review |
| Inconsistent pre-open data | Source-specific completeness and manual import |
| Provider assumptions | Validate Upstox coverage and licensing before dependency |
| Regime dependence | Show date range and optional market context |
| Definition drift | Pattern and criterion versioning |
| Duplicate counts | NSE-only scope and one NSE listing record per IPO |
| AI rerun inconsistency | Preserve old prompt/model analyses |
| Retention limitations | Store permitted references/hashes and record restrictions |
| Chart-layout sensitivity | Standardized chart templates |
| Historical frequency mistaken for probability | Prominent wording and denominator display |
| Overcomplex MVP | Defer quantitative scoring and advanced validation |

---

## 20. Incremental development roadmap

## Sprint 1 — Historical IPO research foundation

### Objective

Create a trustworthy, searchable visual journal of historical NSE IPO listing sessions.

### Features

- IPO and NSE listing records
- Fundamental data entry/import
- Pre-open data entry/import when available
- Historical one-minute OHLCV import
- First-15-minute and full-session charts
- Raw-data provenance
- Data-quality and missing-data states
- Research notes and tags
- IPO explorer and search
- Upstox coverage/licensing validation

### Backend/data

- Initial data schema
- Import validation
- Provider adapters with explicit capabilities
- Provenance and audit metadata
- Chart artifacts

### Frontend

- IPO explorer
- IPO detail view
- Pre-open timeline
- Full-session chart
- First-15-minute chart
- Notes and tags

### AI

Optional basic chart-description experiment, treated as unapproved research output.

### Acceptance criteria

- A user can import or manually enter a historical NSE IPO.
- Missing pre-open data is represented honestly.
- First-15-minute and full-session charts reconcile to imported OHLCV.
- The user can search, annotate, and revisit records.
- No numerical or predictive claim is required.

## Sprint 2 — Manual group discovery

### Objective

Enable exploratory grouping and AI-assisted comparison.

### Features

- Manual IPO groups
- Side-by-side charts
- Group notes and tags
- AI comparison with commonalities, differences, and exceptions
- Evidence references
- Draft pattern proposals

### AI integration

Send selected charts, structured facts, and group notes. AI output remains an unapproved interpretation.

### Acceptance criteria

- Any number of selected IPOs can form an exploratory group.
- AI can explain similarities and limitations without forcing consensus.
- Counterexamples and human edits are preserved.
- Group discussion can be saved and revisited.

## Sprint 3 — Three-layer pattern and historical outcome records

### Objective

Represent full-session behavior, early recognition, and later behavior separately.

### Features

- Three-layer pattern schema
- Historical full-session observations
- Early recognition observations
- 30-minute, 60-minute, and remaining-session visual review
- Qualitative historical outcome records
- Simple deterministic counts when definitions are clear
- Numerator, denominator, exclusions, and provenance

### Acceptance criteria

- Full-session behavior cannot be used as early recognition evidence without an explicit early criterion.
- Every displayed historical count includes its denominator and quality exclusions.
- Statistical classification is not silently introduced.

## Sprint 4 — Approved pattern library and explainability

### Objective

Create the human-controlled, versioned pattern library.

### Features

- Pattern proposal, review, approval, rejection, and retirement
- Pattern definition versions
- Supporting examples and counterexamples
- Criterion comparison UI
- Strong, partial, contradictory, no-match, and insufficient-data states
- AI/human/factual evidence labels
- Audit history

### Acceptance criteria

- AI cannot approve or silently change a pattern.
- Old pattern versions remain available.
- Every pattern association exposes evidence and uncertainty.
- No-match is a valid result.

## Sprint 5 — Live contextual matching

### Objective

Analyze a newly listed IPO using only data available at 10:15 IST and preserve what was known.

### Features

- Live fundamental and pre-open capture
- First-15-minute chart and OHLCV
- Cutoff-safe match input
- Approved pattern comparison
- Historical examples and later-outcome evidence
- No-match/partial-match interactive discussion
- Snapshot target lock by 10:20
- Prospective versus retrospective labels
- Later outcome attachment and optional review

### Acceptance criteria

- No post-10:15 data enters matching or AI input.
- The original snapshot becomes immutable.
- Later data cannot modify shown historical matches or notes.
- A delayed or retrospective record is visibly labeled.
- The user can continue a no-match discussion without creating an approved pattern.

## Sprint 6 — AI-assisted independent discovery and later quantitative research

### Objective

Explore whether deterministic grouping and AI can help discover behavior missed manually.

### Features

- Candidate feature extraction
- Simple grouping/search
- Candidate similarity
- AI-assisted group explanations
- Human review
- Later/unseen-case review
- Optional lightweight numerical methods
- Optional numerical outcome classification
- Optional volatility normalization
- Optional statistical validation

### Promotion gates

Advanced components require:

- Stable historical data
- Clear versioned pattern and outcome definitions
- A documented problem not solved by the visual workflow
- A measurable improvement over simple matching
- No loss of explainability
- Human review

---

## 21. Acceptance criteria for the overall MVP

The MVP is complete when:

1. Historical NSE IPO records can be created and searched.
2. First-15-minute and full-session charts can be studied.
3. Data gaps are represented honestly.
4. Users can create manual exploratory groups.
5. AI can compare selected IPOs and explain similarities and exceptions.
6. A pattern has separate full-session, early recognition, and outcome descriptions.
7. Humans approve and version patterns.
8. Every IPO-pattern relationship has evidence-level explainability.
9. Uncertainty, partial match, and no match are valid states.
10. A 10:15 live snapshot is immutable and targets locking by 10:20.
11. Post-cutoff live information cannot affect the original match.
12. Historical counts always include numerator, denominator, and exclusions.
13. No AI-generated unsupported forecast probability appears.
14. No-match discussion does not automatically create or approve a pattern.
15. New AI reruns create new versions.
16. No trade or buy/sell functionality exists.

---

## 22. Definition of done

A sprint is done only when:

- Its documented features work end to end.
- Relevant data and audit records are persistent.
- Data-quality and failure states are visible.
- Acceptance tests pass.
- Human and AI responsibilities remain separated.
- No future data can cross a live cutoff.
- Relevant definitions and analyses are versioned.
- Documentation reflects actual behavior.
- No unsupported predictive or trading claims are introduced.

---

## 23. Resolved decisions

1. **Exchange:** NSE only; BSE ignored by the MVP.
2. **Provider:** Upstox is intended, but capability, coverage, retention, and licensing must be verified.
3. **Pattern thresholds:** No arbitrary MVP minimum thresholds.
4. **Matching:** Visual and criterion-based comparison only in the MVP; no similarity score.
5. **Outcome definitions:** Detailed numerical outcome classification deferred.
6. **Volatility normalization:** Deferred to the quantitative-analysis phase.
7. **Live cutoff:** 10:15 IST with a 10:20 IST target lock; no post-cutoff information in the original match.
8. **Historical records:** Prospective, retrospective, and incomplete prospective records are explicitly distinguished.
9. **Manual groups:** Exploratory grouping has no restrictive minimum-size rule.
10. **Market context:** Display when available; not mandatory for initial matching.
11. **AI reruns:** New model or prompt runs create preserved analysis versions.
12. **Retention:** Retain core research records long-term subject to provider licensing and storage.
13. **Product type:** Historical pattern research and live contextual matching, not an autonomous prediction system.
14. **MVP style:** Visual-first and qualitative, with underlying data used for verification.
15. **Quantitative work:** Similarity scoring, detailed statistics, volatility normalization, and advanced validation are later-phase work.

---

## 24. Remaining decisions

These genuinely require your confirmation, a provider test, or a later implementation/design decision:

1. **Upstox historical and live pre-open coverage:** Which IPO pre-open fields, dates, snapshots, and retention are actually available under the intended Upstox account and licensing?
2. **IPO fundamental source:** Should Upstox IPO metadata be primary, or should SEBI/NSE filing data take precedence when fields conflict?
3. **Chart source:** Should charts be generated locally from imported OHLCV, uploaded manually, or both? Recommended default: locally generated from stored data, with optional uploaded reference charts.
4. **Lock behavior after 10:20:** Should the system block editing at 10:20 automatically or visibly warn and lock the last cutoff-safe version? Recommended default: automatic lock when required inputs exist, with an explicit delay warning.
5. **AI model/provider:** Which model/provider is approved for chart interpretation, and are image and market-data processing terms acceptable?
6. **Application hosting and multi-user scope:** Single-user local application, cloud deployment, or future multi-user system?
7. **Retention technology:** Local filesystem/database, cloud object storage, or hybrid storage?
8. **Later quantitative promotion gate:** What evidence will justify moving from qualitative research into numerical similarity or statistical validation?

## 25. Recommended approval state

The plan is ready to guide product/data design and Sprint 1 planning.

Implementation should wait until:

- This document is accepted as the canonical specification.
- Upstox coverage and licensing checks are completed for the intended use.
- The remaining product decisions above are answered or explicitly accepted as defaults.

