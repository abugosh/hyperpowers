---
name: intuition
description: "Brand-informed empirical audit of architecture — finds concern concentration, coupling, shared mutable state, shearing layer mismatches, workaround cascades, mechanism bypass, and drift through structured observation of codebase and model"
---

<skill_overview>
Examine a codebase, and its architecture model if one exists, for concern concentration, hidden and temporal coupling, upward dependencies, shared mutable state, rate-of-change mismatches, workaround cascades, and mechanism bypass. Every finding comes from structural evidence (the dependency graph, request paths, git history, compensating code), never from judging whether the design is simple. The tension report shows both pulls of every tension and resolves none of them; the architect decides.
</skill_overview>

<rigidity_level>
RIGID - The same 9 passes every time, the same report format, the same self-check. A pass is skipped only under the condition written in it. The analytical rigor IS the value.
</rigidity_level>

<when_to_use>
- Something feels structurally wrong and you cannot say why
- A periodic health check, or a check for drift after a significant build
- Before a major feature or a design, to learn the current tensions

**Don't use for:**
- Feature work (hyperpowers:brainstorming), bug fixes (hyperpowers:fixing-bugs), refactoring (hyperpowers:refactoring-safely)
- An opinionated read of whether the design is simple — what is braided, values or places, which complexity is incidental (hyperpowers:fact-or-fiction)
- Checking the model's views against the code (hyperpowers:ponder, REVIEW)
</when_to_use>

<the_process>

## Dispatch -- Run the Analysis in a Subagent

Steps 0-3 never run in the invoking context: several investigator reports feeding nine passes would fill it. The lead dispatches a fresh subagent:

```
Agent tool:
  subagent_type: "general-purpose"
  prompt: |
    Load the skill hyperpowers:intuition with the Skill tool and execute
    Steps 0-3 (prepare audit, gather evidence, run all 9 analysis passes,
    self-check and assemble the report). Prose focus: <verbatim, or "none
    — full audit">.
    Working directory: <pwd>
    Report path: <scratchpad>/intuition-<date>/report.md
    Write the tension report (Step 3 format, including the Architect
    Questions) to the report path per
    skills/common-patterns/report-file-contract.md — pass findings
    appended as each pass completes, then the assembled report — and
    return exactly one line:
    TENSION REPORT: <N> tensions, <D> drift — report: <path>
    It is data for the lead, not prose for a human. Do NOT run Step 4.
```

Do not pass a model override. The analysis inherits the session model, and so do the codebase-investigator dispatches inside Steps 1-2; this is design-tier evidence.

The lead checks the return per the receiving rules in `skills/common-patterns/report-file-contract.md` (file present, `### Audit Outcome` present; one re-dispatch with the same path on a non-compliant return, resuming from the passes already on disk; then escalate with the partial file), reads the report from the file, presents it to the architect verbatim, and runs Step 4.

**If you are the dispatched analyst:** Steps 0-3 are yours. Do not use AskUserQuestion and do not run Step 4. Write to the report path as you go: create the file at Step 0; append each pass's raw findings under `## Pass Findings` as the pass completes (a file that already holds passes is a re-dispatch — resume from the first pass missing); append the Step 3 report after the self-check. `### Audit Outcome` is the terminal section; the Architect Questions follow it. The final message is the one `TENSION REPORT:` line, never the report.

---

## Step 0 -- Prepare Audit

**Announce:** "I'm using the intuition skill to examine your architecture for coupling, concentration, and change-rate tensions."

**Prose focus (optional).** The invoker may describe the audit's focus in a few sentences, e.g., "Examine the auth/payments boundary for tensions this design might interact with." It targets the Step 1 investigation and filters the Step 3 report. Without one, the audit is full and nothing is filtered.

**Architecture model.** Check `ls docs/arch/*.c4 2>/dev/null`.

If a model exists:
- Validate it: `likec4 validate docs/arch/`. On failure, report the errors and halt; queries against an invalid model are unreliable.
- Load it through the LikeC4 MCP: `read-project-summary`, `search-element`, `read-element` for each component, `find-relationships`, and `read-view` for each view in `docs/arch/views/data-flows/`. If the MCP is not available, fail with: "LikeC4 MCP server required. Run: likec4 mcp --stdio"
- No landscape view: warn "No landscape view found. Consider running /ponder to create one." and continue.
- Check freshness (Model Freshness Heuristic, `skills/ponder/SKILL.md`):
  ```bash
  c4_age=$(stat -f %m docs/arch/*.c4 2>/dev/null | sort -rn | head -1)
  commits_since=$(git log --since="@$c4_age" --oneline -- '*.ts' '*.js' '*.rs' '*.py' '*.go' '*.java' '*.rb' '*.swift' '*.kt' 2>/dev/null | wc -l)
  echo "Code commits since last model update: $commits_since"
  ```
  Past the heuristic's threshold, warn "Model may be stale: [N] code-touching commits since the last .c4 update. Consider running /ponder review." and continue.

If none exists, announce: "No architecture model found. Audit will use codebase evidence only." This is still a full audit. Every pass runs on codebase evidence, and the model side of each pass reads "evidence insufficient — codebase only".

**ADRs.** Read every `docs/arch/adr/adr-*.md`, with or without a model: title, status, decision, consequences. They let you skip tensions already accepted and detect drift. For each accepted one, check its age with `git log -1 --format="%ai" -- <file>`; one not modified in 6+ months goes in the report's maintenance notes, not its tensions. If there are none, note "no ADRs found".

---

## Step 1 -- Gather Evidence

**Step 1a.** Dispatch `hyperpowers:codebase-investigator`. With a prose focus, prepend: "Focus this investigation on: [prose focus verbatim]. Apply the standard module-level investigation but prioritize evidence relevant to the focus area."

```
Examine the codebase and report on the following. Stay at module/package level,
not class/function level.

1. MODULE STRUCTURE AND BOUNDARIES
   - Top-level modules/packages and their responsibilities
   - Which modules have clear boundaries (well-defined exports) vs fuzzy boundaries
     (everything exported, or internal details leaking)

2. IMPORT/DEPENDENCY GRAPHS
   - Which modules import from which other modules
   - Any circular import chains
   - Modules with unusually high fan-in (many dependents) or fan-out (many dependencies)
   - Any imports that cross what appear to be abstraction boundaries

3. CO-CHANGE PATTERNS
   - Files or modules that frequently change together in recent commits
   - Changes that span multiple modules (cross-cutting modifications)
   - Any modules that appear independent in structure but coupled in change history

4. ACTUAL CALL PATTERNS
   - How modules actually interact at runtime (function calls, message passing, events)
   - Any interactions not visible in the import graph (dynamic dispatch, reflection,
     shared configuration, environment variables)
   - Any upward calls (lower-abstraction module calling higher-abstraction module)

5. INTERFACE SURFACE AREA
   - What each module exports (public API) vs what it keeps internal
   - Interfaces that seem too broad (exposing internal implementation details)
   - Interfaces that carry multiple concerns (one API serving unrelated purposes)

6. SHARED STATE
   - Global variables, singletons, shared mutable state between modules
   - Configuration that multiple modules depend on
   - Any state that creates hidden coupling between otherwise independent modules

7. COMPENSATING CODE PATTERNS
   - Special-case filters, exception lists, or conditional branches that handle
     one subsystem differently from all others
   - Adapter or translation layers between components that should speak the
     same interface
   - Code whose purpose is to suppress, filter, or work around effects from
     a specific code path rather than to deliver end-user value

8. FIX CLUSTERING (from git history)
   - Clusters of related fixes in the same area within short time windows
     (e.g., 3+ related commits in the same module within 2 weeks)
   - Areas where commit messages reference workarounds, fixes for side effects,
     or handling special cases
```

**Step 1b.** When those results are in, dispatch a second `hyperpowers:codebase-investigator` for the data flows. It adds to the structural evidence and does not replace it.

```
Based on these structural findings: [include Step 1a results]
[If model is loaded, also include: elements and relationships from LikeC4 MCP]

Trace data flows at module level:
1. For each entry point in the codebase, trace the request path through modules. Which modules participate in each request path?
2. Identify data flows between modules that suggest implicit structural relationships.
   [When model is loaded: note flows with no declared relationship in the architecture model (undeclared flows).]
3. Identify implicit ordering: which modules must process data before others?
   [When model is loaded: note whether this ordering is captured in the model relationships.]

Report at module level. [When model is loaded: reference LikeC4 element names where modules map to components.]
```

**No codebase (design-phase model only):** skip this step and note in the report: "Audit based on model evidence only — no codebase to verify against."

---

## Step 2 -- Run 9 Analysis Passes

Run every pass on whatever evidence exists; each may produce zero or more tensions. **Model** evidence applies when a model is loaded, **flow** evidence when Step 1b ran. Two pulls with legitimate gains and costs make a tension.

Before recording one, check the ADRs. If an accepted ADR covers the exact structural choice, skip it and note "Accepted via ADR-NNN: [title]". If the code contradicts an ADR, record it as drift.

Stay at the component and module level. Class hierarchies and function signatures are inner-loop territory.

### Pass 1: Concern Concentration

One module on the paths of features that otherwise share nothing.

- **Model:** components whose description mentions unrelated concerns, or that appear in edges for unrelated interactions
- **Codebase:** modules importing from several unrelated domains; files holding logic for independent concerns
- **Flow:** modules on the request paths of unrelated features (checkout and reporting, say)

**Name:** "[Module] concentrates [Concern A] and [Concern B]"

### Pass 2: Interface Analysis

Interfaces that carry more than one concern or leak implementation details.

- **Model:** IN/OUT contracts mixing different kinds of operation; interfaces exposing internal structure; edges whose description implies the caller knows the implementation
- **Codebase:** exported APIs serving unrelated purposes through one surface; callers that must understand internal state; data structures crossing a boundary with implementation details in them

**Name:** "Interface between [A] and [B] carries [Concern X] and [Concern Y]"

### Pass 3: Temporal Coupling

Things that must happen in an order nothing states.

- **Model:** components that interact (relates_to) with no sequencing (no blocks edge); initialization order missing from the model; contracts that imply order ("call X before Y")
- **Codebase:** modules that always change together; initialization that breaks if reordered; event handlers that assume an execution order
- **Flow:** paths where A must process data before B and neither the model nor the code structure says so

**Name:** "[A] and [B] have implicit ordering dependency not captured in [model/code structure]"

### Pass 4: Hidden Dependencies

Dependencies that exist but are not visible in declared structure.

- **Model:** components with no declared dependencies that seem to need some; missing edges between components that clearly interact; shared vocabulary without a declared relationship
- **Codebase:** imports or calls not reflected in the model or not obvious from the module structure; shared configuration or environment variables; dynamic dispatch or events hiding a concrete dependency; shared data formats with no explicit contract
- **Flow:** flows between modules with no declared edge, or visible only when a request is traced end to end

**Name:** "[A] depends on [B] through [mechanism] but [model shows no relationship / dependency is not structurally visible]"

### Pass 5: Structural Dependency Direction

Dependencies flow from orchestration (higher abstraction) toward data access and infrastructure (lower). One that points upward makes independent change difficult.

- **Model:** edges from a lower-abstraction component to a higher one; orchestration components holding business logic; data access components holding business rules; utility components depending on domain ones
- **Codebase:** upward imports (data modules importing orchestration, utilities importing domain modules); business logic in orchestration or data access; data access code in business logic; domain-specific code in utilities

**Name:** "[A] (lower abstraction) depends on [B] (higher abstraction) — upward dependency"

### Pass 6: Shared Mutable State

Mutable state shared between modules: a coupling channel the dependency graph does not show.

- **Model:** relates_to edges that stand for shared mutable state; components that both read and write the same state
- **Codebase:** global mutable state used by several modules; singletons carrying mutable state between components; caches or registries creating hidden state dependencies

**Name:** "[A] and [B] share mutable state [S] creating hidden coupling"

### Pass 7: Rate-of-Change Mismatch (Brand's Shearing Layers)

Modules inside one boundary that change at significantly different rates: evidence that the boundary does not follow the shearing layers. History is available with or without a model.

History depth, noise filtering, and counting are in `skills/common-patterns/change-history.md`. Below its skip threshold, skip this pass and note "Insufficient commit history for rate-of-change analysis (N commits). Pass 7 skipped."; below its warn threshold, carry its warning into the report.

1. Run that file's counting command yourself and group the per-file counts by top-level module. Record its filtering line (it goes in the report), the counts sorted by frequency, and any module whose commits were all filtered out ("no signal after filtering").
2. Compare modules in the same component, or, without a model, under the same parent directory or apparent boundary. A 5:1 ratio is a signal: 25 changes against 5.

**Name:** "Rate-of-change mismatch between [A] and [B]"
- Components: each with its rate, [A] (fast: N commits/month), [B] (slow: M commits/month)
- Pull 1: keep coupled. Gain: simpler architecture, fewer interfaces. Pull 2: decouple. Gain: [A] moves at its natural rate without dragging [B].
- If you assume: [A]'s rate will slow as the feature stabilizes / [A]'s rate reflects a real shearing layer
- Observation: [N] co-changes in [period], and [M] times [A] changed alone

### Pass 8: Workaround Cascade Detection

Code that compensates instead of building value. One workaround is not a cascade: look for 2+ compensating patterns in the same area, all handling special cases for the same subsystem or code path, and report each cluster as one cascade. Pass 1 may flag the same module; that is expected, and this pass adds that the concerns are symptoms.

**Skip if:** no codebase.

- **Model:** adapters that exist only to bridge one subsystem to the interface every other uses; edges that duplicate an existing interaction through another mechanism
- **Codebase:** filtering by source rather than content ("if this came from X, exclude from Y"); messages or labels that branch on which path produced the data; code suppressing effects the standard mechanism would not cause; hardcoded exception lists for one subsystem; translation between components that should share an interface; 3+ related commits in one area in a short time, especially ones naming workarounds or side effects
- **Flow:** paths through adapter, filter, or translation modules that parallel paths skip

**Name:** "Workaround cascade in [area] (compensating for [subsystem])"
- Pull 1: the accommodations are necessary, because [subsystem] has different needs. Gain: handles real differences. Cost: maintaining N workarounds. Pull 2: they compensate for a shortcut in [subsystem]; address it at the source. Gain: the N workarounds go away. Cost: reworking its approach.
- If you assume: [subsystem]'s differences are inherent and permanent / it could use the mechanism the others use
- Cascade members: a numbered list, `[file:line] — [what this workaround compensates for]`

### Pass 9: Mechanism Bypass Detection

A subsystem reaching the same outcome by a parallel path instead of the standard mechanism: the likely root cause of a cascade. This pass works only from Pass 8's clusters, because a blind scan for parallel mechanisms produces false positives.

**Skip if:** Pass 8 found zero cascades.

For each cascade, dispatch a targeted `hyperpowers:codebase-investigator`:

```
Pass 8 found a workaround cascade in [area] compensating for [subsystem].
Cascade members:
  [list cascade members from Pass 8 output]

Investigate:
1. What is the STANDARD mechanism that other subsystems use for the same
   outcome in this area? (e.g., the standard event system, the standard
   data pipeline, the standard API pattern)
2. How does [subsystem] achieve that same outcome? Trace its actual code path.
3. Where do the two paths DIVERGE? Identify the fork point — the place
   where [subsystem]'s path splits from the standard mechanism.
[When model is loaded, also:]
4. Check the architecture model: does [subsystem] have edges that duplicate
   an existing interaction pattern through a different mechanism?

Report:
- Standard path: [entry point] -> [module A] -> [module B] -> [outcome]
- Bypass path: [entry point] -> [different modules] -> [same outcome]
- Fork point: [where the paths diverge]
- Or: "No parallel path found — cascade exists but root cause is unclear"
```

**Bypass found. Name:** "Mechanism bypass in [subsystem] (causing cascade in [area])"
- Components: the subsystem's modules on the bypass, and the modules on the standard path
- Pull 1: the bypass is intentional, because [subsystem] has requirements the standard mechanism cannot serve. Gain: [subsystem] works free of its constraints. Cost: N workarounds downstream. Pull 2: it is a shortcut, and [subsystem] could use the standard mechanism. Gain: the N workarounds go away. Cost: reworking [subsystem].
- If you assume: the standard mechanism cannot meet those requirements / it can, with adaptation
- Evidence: the standard path, the bypass path, and the fork point, as the investigator reported them
- Linked cascade: its name and its members

**No parallel path found. Name:** "Workaround cascade in [area] — root cause unclear"
- Pull 1: there is a root cause not visible in the current code (a past decision, an external constraint, removed code); investigate further. Gain: may find the cause. Cost: the investigation. Pull 2: the members are independent and cluster by coincidence; evaluate each alone. Gain: each is judged on its own. Cost: may miss a shared cause.
- If you assume: the clustering is not coincidental / it is
- Evidence: what was searched and not found
- Linked cascade: its name

---

## Step 3 -- Self-Check and Present

### Self-Check (MANDATORY, every time)

Draft the report in the format below, then scan all of it, the Architect Questions included, before appending it to the file. Look for language that recommends, ranks, or orders. Careful authors still write it without noticing, so "the output looks fine" is not a reason to skip the scan.

| Kind | Words | Rewrite as |
|------|-------|------------|
| Recommendation | should, must, recommend, better, prefer, ideally, consider changing, the best approach, however I think | What the code currently does, or a comparison of tradeoffs |
| Severity | critical, high / medium / low, severe, urgent, important, minor | A structural observation: "affects N downstream nodes", "3 files import across this boundary" |
| Ordering | address first, most pressing, primary concern, resolve before | Nothing; remove it |

Rewrite any tension that contains one until both pulls are stated equally.

### Assemble the Report

**Filtering by focus.** With a prose focus, tensions that touch it are reported in full. One touches the focus when any of its components or modules is named in or implied by the focus, or is one hop from one that is. List the rest under "Tensions Outside Focus (one-line summaries)", each as "- [Tension Name] — Components: [A], [B] — [the kind of analysis that surfaced it]". A re-run without a focus gives them in full.

The report follows the Audience Contract (`skills/common-patterns/prose-style.md`, The Reader). Every tension uses the format below; Passes 7-9 add their own lines after the evidence.

```
## Architectural Intuition Report

**Focus:** [prose focus verbatim, or "full audit (no focus provided)"]
**Model:** [System name from LikeC4, or "none — codebase-only audit"]
**Components audited:** [count from model, or "N/A — no model"]
**Modules analyzed:** [count from codebase]
**Evidence sources:** [model + codebase | codebase only]
**ADRs reviewed:** [count, or "none found"]
**Dynamic views checked:** [count, or "none", or "evidence insufficient — no model"]

---

### Tensions Found

## Tension: [Descriptive Name]
**Components/Modules:** [Component A], [Component B]
**Found by:** [the kind of analysis that surfaced this — e.g., change-frequency comparison, dependency-direction check, workaround clustering]
**Pull 1:** [Structural choice] -- Gain: [what you get]. Cost: [what you pay].
**Pull 2:** [Alternative choice] -- Gain: [what you get]. Cost: [what you pay].
**If you assume:** [condition that makes Pull 1 correct].
**If you assume:** [condition that makes Pull 2 correct].
**Structural observation:** [neutral fact -- e.g., "affects 3 downstream nodes",
  "both modules changed together in 7 of last 10 commits"]
**Evidence:** [specific codebase/model evidence that surfaced this]

---

[Repeat for each tension]

### Accepted Tensions (Skipped)

- ADR-NNN: [title] -- [which tension this covers]

### Drift Detected

## Drift: [ADR-NNN title]
**Declared:** [What the ADR says should be true]
**Observed:** [What the codebase actually does]
**Evidence:** [Specific files, imports, or patterns that show the divergence]

---

[Repeat for each drift]

### ADR Maintenance Notes

- ADR-NNN: [title] — last updated [date] (6+ months ago, consider reviewing)

[Omit section if no ADRs are stale, or if no ADRs exist]

### Module Summary

| Component/Module | Tensions | Notes |
|------------------|----------|-------|
| [name] | [count] | [blank] |

### Audit Outcome

**Tensions found:** [count]
**Accepted (via ADRs):** [count]
**Drift detected (ADR):** [count]
**Rate-of-change mismatches:** [count, or "skipped — insufficient history"]
**Change-frequency filtering:** [the filtering line from change-history.md]
**Workaround cascades:** [count, or "none"]
**Mechanism bypass:** [count, or "skipped — no cascades" or "none — cascades without identified bypass"]
**Model-vs-code accuracy:** not checked here — /hyperpowers:ponder audits the model against the code.
**Stale ADRs (6+ months):** [count, or "none"]
**Clean (no tensions, no drift):** [yes/no]

[If clean:]
All components/modules passed audit. No structural tensions detected.

[If tensions found:]
[count] tensions are open for the architect.
```

### Architect Questions

Put these after the report. They invite reflection and recommend nothing. Omit them when zero tensions were found.

```
### Architect Questions

1. **Meadows (leverage):** Where in this system would a small structural
   change produce a disproportionately large behavioral shift?

2. **Meadows (fixes-that-fail):** Which of these tensions, if "fixed" in
   the obvious way, would create a new tension elsewhere?

3. **Alexander (wholeness):** Which component boundaries feel forced rather
   than discovered — imposed on the code rather than emerging from it?

4. **Rao (legibility):** Which parts of this architecture exist to make the
   system legible to its maintainers rather than to serve its users?
```

---

## Step 4 -- Resolution Protocol

The lead runs this with the architect and stays as neutral as the report: no lean of its own on any tension, and no option marked as recommended.

**A second read first.** After presenting the report, ask once whether the architect wants hyperpowers:fact-or-fiction's read on these tensions: an opinionated critique that says which pull it would take and why, and what the structure cannot show. Ask even when the audit found no tensions; the critique then carries only what the structure cannot show. On yes, load hyperpowers:fact-or-fiction with the Skill tool, dispatch its Chained from intuition block with this report's path, and present its Critique section verbatim. Each resolution question below then carries the critic's one-line lean for that tension, labeled as fact-or-fiction's — this audit's own text stays neutral. After the last picked tension, run fact-or-fiction's pick-list for its findings outside the tensions. On no, resolve as below.

**Then ask which tensions to take up.** List them numbered, one line each, grouped by what they share: a module, a missing boundary, one past decision. Put the largest group first, and name the shared thing and the tensions it covers. A group states what is shared and recommends nothing. Ask in plain text which numbers or groups the architect wants to resolve now. The rest are deferred, with no further question.

**For each one picked,** ask the question below. A group picked whole is one item: one question, one ADR, and one issue when it is resolved.

```
AskUserQuestion:
  question: "How do you want to resolve: [Tension Name]? Say skip to leave it for a future audit. [when a critique exists: fact-or-fiction leans: <its line for this tension>]"
  header: "Tension"
  options:
    - label: "Accept"
      description: "Create ADR documenting why this tension is acceptable. No code changes."
    - label: "Resolve"
      description: "Create ADR documenting the decision + forge issue for the restructuring work."
    - label: "Brainstorm"
      description: "This tension is complex — hand off to /brainstorm with tension as context."
    - label: "Investigate"
      description: "Need deeper evidence before deciding — dispatch codebase-investigator for targeted analysis."
```

**Accept.** Write an ADR to `docs/arch/adr/adr-NNN.md` from `skills/common-patterns/adr-template.md`, titled "Accept [tension name]": the observation and evidence as context, the architect's reasoning as the decision, and what stays true as the consequences.

**Resolve.** Write an ADR for the structural decision, describing the structure once the work is done. Then a forge issue for the work, titled `Resolve tension: <description>`, whose body carries the ADR reference, the modules to change, and the expected outcome. Show that title and body, file it on approval per `skills/common-patterns/forge-detection.md` (Issues), and record `#<N>` under the ADR's Consequences. The Resolve answer chose the path; the filing waits on the text. The work lives in the forge, never in bd (`skills/using-hyper/SKILL.md`, Where work is tracked).

**Brainstorm.** Hand off to hyperpowers:brainstorming with the tension's name, both pulls, observation, and evidence.

**Investigate.** Ask what the architect wants to know, dispatch codebase-investigator with those questions, present what it found, and ask the resolution question again.

**Skip, or not picked.** The tension is deferred to a future audit. Go on.

### Linked Pass 8+9 Findings

When Pass 9 found a bypass, present it and its cascade as one item, never the cascade on its own. The cascade is a symptom, so resolving, accepting, or brainstorming the bypass covers both: one ADR, and one issue when it is resolved. When no bypass was found, present the cascade as its own tension, with Pass 9's "root cause unclear" as information.

### Model Bootstrapping (via /ponder)

When a Resolve decision creates a meaningful boundary between modules and no `docs/arch/*.c4` exists, invoke `/hyperpowers:ponder` in BOOTSTRAP mode with the tension's component names, descriptions, and the relationship just decided (`skills/ponder/SKILL.md`). Accept and Skip never bootstrap. When it returns, announce: "Architecture model bootstrapped via /ponder. Future audits will load the model."

</the_process>

<examples>
Five worked examples (audit with a model, codebase-only audit, one that makes recommendations, drift detection, one that skipped the self-check) are in `examples.md`. Read it when you need a concrete reference.
</examples>

<verification_checklist>
**Analyst, before returning:**
- [ ] Model loaded or codebase-only announced; ADRs read and their ages checked
- [ ] Both investigator dispatches made (when a codebase exists)
- [ ] All 9 passes in the file, or skipped under their own condition with the reason stated
- [ ] Accepted tensions skipped with a note; contradicted ADRs reported as drift
- [ ] Every tension in the report format, at module level, with evidence
- [ ] Self-check run over the whole report
- [ ] `### Audit Outcome` present; the final message is the one `TENSION REPORT:` line

**Lead, Step 4:**
- [ ] Report presented verbatim
- [ ] The fact-or-fiction read offered once, before the first resolution question
- [ ] Every tension on the pick-list; a resolution question only for those picked; linked findings presented as one
- [ ] ADRs written for Accept and Resolve; issues filed only after their text was approved
</verification_checklist>

<integration>
**Calls:** hyperpowers:codebase-investigator (Steps 1a and 1b, Pass 9, Investigate), hyperpowers:fact-or-fiction (Step 4, on a yes), hyperpowers:ponder (bootstrap), hyperpowers:brainstorming (Brainstorm). No internet-researcher: the audit uses only model and codebase evidence.

**Called by:** the user, via `/hyperpowers:intuition`; offered by hyperpowers:consider, hyperpowers:brainstorming, and hyperpowers:preordain on structural friction or a YES in the Architecture Impact Check.

The tension report is not persisted. ADRs, forge issues, and a bootstrapped model are.
</integration>
