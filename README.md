# CHART Risk Intelligence: Dashboard Prototype

A working design prototype of the risk-intelligence platform for the CHART Claim
Analysis Capability, built by MAPS Technologies.

> **All data in this prototype is synthetic.** No CHART claim information has been
> processed. Every matter number, finding, member hospital, provider name and
> figure is invented for design review.

---

## What this is

A single self-contained HTML page. No build step, no dependencies, no server.
Open `index.html` in any browser and it runs.

It exists to settle one question ahead of the engagement: **what should the
platform actually show?** Each panel is labelled with the CHART objective or
parameter it serves, so coverage can be checked against CHART's own document
rather than argued about. The companion document is *MVP – Proposed Scope: CHART
Risk Intelligence*, and every view named there corresponds to a panel here.

## The two environments

CHART's note of 5 November defines risk management and claims evaluation as two
distinct phases, in two separate environments. The prototype implements that, and
the switch at the top of the page moves between them.

| Environment | Holds |
|---|---|
| Risk Management & Patient Safety | Clinical risk signals, clinical review, patient-safety analysis, mitigation |
| Claims & Litigation | The individual claim: liability, causation, valuation, claims strategy, the committee memorandum and the committee docket |

The separation is enforced rather than displayed. A clinical finding on an **open**
matter is not hidden from the claims environment; it is absent from it: from the
matter view, from the search index, from the document register, from the committee
memorandum and from the committee pack. Moving between environments is recorded on
a crossing record.

This is the one rule worth testing if you are evaluating the prototype. Open any
matter in Claims & Litigation and you get the claim, its coding and its documents,
with the clinical analysis replaced by a notice saying where it is held. Search for
a phrase from that analysis and the claims environment will not find it. Switch to
Risk Management & Patient Safety and both come back.

## Views

| Tab | Environment | Covers |
|---|---|---|
| Overview | Risk | Daily working view: what changed overnight, the clinical review queue, the priority matters |
| Clinical risk | Risk | Findings by category, standard-of-care issues, contributing factors, responsible service, severity |
| Mitigation & trends | Risk | Trend over time, where to focus, whether mitigation is working |
| Members | Risk | Normalized per-member rates and activity |
| Developing claims | Claims | Open matters under analysis, information gaps, document intake, committee memoranda |
| Claims support | Claims | Liability factors, severity factors, posture considerations, comparable matters |
| Claims committee | Claims | The docket for the next meeting, each matter's memorandum and the state of its supporting documents |
| Reports | Both | The proposed report catalogue, alert routing, distribution |
| Scope & method | Both | Separation of the environments, protections, crossing record, scope boundaries, acceptance, model governance |

## Worth clicking

**Any table row** opens the matter: the quoted record, the citation to document and
page, a chronology with the entries the finding rests on marked, the document and
correspondence register, and the disposition control.

**The CHART Claim Memorandum**, in the Claims & Litigation environment, on CHART's
own committee template approved 2 September 2026. Open it from any matter, from the
committee list on the claims overview, or from the committee docket. Every populated
field names its source, whether the claims system, the matter file, or composed by
the platform, and the valuation fields state that the platform does not generate
them rather than sitting empty.

**The claims committee dashboard**, which is where the memorandum and its supporting
documents meet. The docket carries the matters scheduled for the next meeting; each
one opens its memorandum, and the committee pack opens from inside that. The pack is
a defined set of eight documents per matter, from the case assessment report through
to the claim notes, each shown as received with a date or outstanding with the
reason. A pack is complete only when every slot is filled, so a gap is visible before
the meeting rather than during it. This is what a separate set of committee materials
in a document store would otherwise be doing.

**Search**, in two modes. A quick record lookup reads identifiers: matter numbers
with or without punctuation (`CH-2411`, `CH2411` and `2411` all find the one
matter), document IDs, member hospitals and the people named in each matter. A
global query reads the whole record and resolves a person by name, credential,
role or specialty. A record lookup that finds no identifier widens to the global
pass rather than returning nothing, and says so.

**The date range**, a calendar where you designate a start and an end date, with
all matters and policy year to date as standing options. Any range can be saved as
your own default.

**The member hospital filter.** Selecting one member recomputes every figure on the
page. Comparisons stay against the full CHART book, so the basis of comparison
does not shift.

**The provisioning control**, which switches between both roles, risk management
only, claims only, outside counsel limited to assigned matters, and the claims
review committee. Each shows a different book.

**Customize this page**, which reorders or hides cards per user and per role.

**The Show control**, which switches between full capability, Phase 1 and MVP:
51 panels down to 20. Sequencing is visible rather than asserted.

**The four Requested views**, which are the subject of the next section. They appear
only under full capability. Phase 1 and MVP never show them, because they are in
neither.

## Capability CHART asked for that is not classified

Four capabilities were requested at the demonstration of 13 November 2026 and belong
in no release. They are not in the first release, they are not scheduled, and MAPS is
not proposing where they sit. They are built here so that CHART can judge what it is
being asked to place, and they carry a fifth stage chip, **Requested**, in a muted
grey that does not resemble the four scheduled bands.

| View | Where | Raised by | Decision |
|---|---|---|---|
| A category resolved by specialty, provider type and department | Clinical risk | John | 24 |
| A prompt inside a matter | Claims support | MAPS, endorsed by Donna | 23 |
| A report asked for in plain words | Reports | Donna | 23 |
| Seen at one member, and the members doing the same work | Members | John | 23 |

The last three are analytical capability rather than views, and each carries the
parameter P.5 boundary on its face: the platform supports professional judgment and
makes no determination of its own. They are a single decision for that reason.

Two points worth testing. The in-matter prompt obeys the environment it is opened
in: ask it what drives a matter in Claims & Litigation and it will tell you that
contributing-factor analysis is patient safety work held elsewhere, rather than
answering. And the plain-words reader reports what it did not use, so the boundary
of its attention is visible in every answer rather than inferred from a wrong one.

These correspond to section 6.6 of *MVP – Proposed Scope*, decisions 23 and 24 there,
and OQ-23 and OQ-24 of the BRD.

## Design decisions carried from the scope work

- Findings carry an **evidentiary grade** (supported / recorded / proposed). A cause
  is asserted only at the supported threshold.
- Every assertion traces back to its source document and page (objective 1A.7). A
  finding that cannot be cited to a passage in the record is not displayed at all.
- Open-matter clinical findings are **protected on creation** and inert until a
  named reviewer dispositions them (parameter P.4). **The disposition states are
  not settled.** The prototype was built on the assumption that a reviewer submits
  a finding to the PSO; CHART corrected that on 13 November. There is no
  submission step, because the deliberations take place under the auspices of the
  PSO. The control is held as built rather than rewritten to a workflow CHART has
  not yet defined.
- A **reviewed and not flagged** panel shows the boundary of the system's attention
  (parameter P.5).
- **No system-generated claim value** on an open matter. Severity-associated factors
  and comparables only (objective 1A.2). The committee memorandum, which is the one
  document that asks for a valuation, states that the platform does not produce it.
- **Identification of involvement is not evaluation.** The provider page retrieves
  what the record contains and makes no credentialing or peer-review determination,
  and no scoring or ranking of any individual (parameters P.3 and P.5).
- Clinical coding follows the CRICO CBS convention: responsible service, major
  allegation, clinical severity, contributing factors.
- Financial metrics follow standard medical professional liability practice:
  incurred indemnity and ALAE shown separately, frequency, severity,
  report-to-close lag.

## Files

| File | Purpose |
|---|---|
| `index.html` | The prototype. This is what GitHub Pages serves. |

## Publishing with GitHub Pages

1. **Settings** → **Pages**
2. Source: **Deploy from a branch**
3. Branch: `main`, folder: `/ (root)` → **Save**
4. Wait about a minute. The URL appears at the top of that page:
   `https://<your-username>.github.io/<repo-name>/`

**Before you publish:** GitHub Pages on a free account only works from a **public**
repository, which means anyone with the URL can open the page and search engines can
find the repo. The page carries a `noindex` tag, but the repository itself is still
public. For a CHART-branded prototype, consider GitHub Pro (private repos can serve
Pages) or a host that supports password protection.

**After you publish:** browsers cache the old page aggressively. If the build badge
at the top of the page still shows the previous version, hard-refresh
(Ctrl+Shift+R, or Cmd+Shift+R on a Mac) before concluding the upload failed.

## Status

Prototype build 1.11, 20 December 2026. For discussion, not a commitment to scope,
schedule or cost. The build and date shown in the page header are the version of
record.

| Build | What changed |
|---|---|
| 1.11 | The four requested capabilities above, as working views under a new Requested stage. |
| 1.10 | Objective references added to the committee cards. |
| 1.9 | Four cards had been sitting outside their sections, so the release filter did not reach them and Phase 1 capability showed on an MVP page. All four are now inside the section they belong to. |
| 1.8 | Closed a defect in which clinical analysis of open matters could reach the Claims & Litigation environment on some matters, through the matter view and through the search result headline. |

The separation between the two environments is verified on every build across all 47
matters, in both search modes and in both environments: clinical analysis of an open
matter reaches the claims environment on none of them, and every finding remains
reachable in risk management. That check is the one worth re-running against any
change to this page.
