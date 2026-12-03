# Juno · Company-wide alignment view (prototype)

Juno maps all planned work across the company to executive priorities, so leaders can see where effort is concentrated, thin, or disconnected from the vision.

**Status:** Clickable prototype. All data is illustrative sample data. Nothing is connected to real systems.

## Who uses it

| Role | How they use it |
|---|---|
| Executives, chiefs of staff, strategy/biz-ops | Primary. The chief of staff is the likely daily user, prepping exec reviews. |
| VPs and directors | Secondary. Filter to their org, see how its work compares with the priorities, adjust before leadership asks. |
| PMs and team leads | Occasional. Contributors, not consumers. They confirm or reject an inferred link in one click. |

## What it replaces

- Chasing teams for status and goal links by email and spreadsheet.
- Reconciling decks, roadmaps and trackers by hand, including deduplicating the same initiative under two names.
- Building the alignment slide for each exec review. The map is the source; the slide is a snapshot.
- Discovering orphan work and uncovered priorities late, in a review or after a miss.

**Not replaced:** judgment calls. Whether to cut an orphan, fund an under-covered priority, or resolve conflicting team claims stays with humans. Juno makes those conversations start with the same facts, earlier.

## Screen structure

A single dashboard page with a header, a KPI strip, an optional confirmation queue, and three tabs.

### Header and controls
- Plan period, total FTE, project count, last sync time and sources (Jira, Notion, Slack, roadmap deck).
- **View by org** filter (VP view). Targets stay company-wide.
- **Copy slide snapshot** (stub in the prototype).
- **Reset demo** restores the sample data.

### KPI strip
1. Aligned effort: % of FTE linked to a priority.
2. Orphan work: FTE and project count. Click opens the Orphan tab.
3. Priorities under-covered: "n of 6", split into uncovered and thin. Click opens the Uncovered tab.
4. Links awaiting confirmation: count. Click opens the one-click queue.

### Tab 1 · Coverage by priority
- One row per priority: name, owner, FTE, bar of actual share vs target tick, share %, status tag.
- Bar shows **confirmed** work (solid) and **inferred by Juno** work (striped).
- An "orphan" row at the bottom links to the Orphan tab.
- Click a priority to open the detail panel:
  - Juno's read (interpretation) and the **decision for the owner** (Juno does not decide).
  - Linked projects, each marked Confirmed or Inferred, with expandable evidence: sourced facts, Juno's read, confidence (High / Medium / Low) and the reason.
  - Inferred links have **Confirm / Reject** buttons.
  - Possible duplicates are flagged with a recommendation that a human merges them.
  - Unlinked projects that might belong to this priority, with a **Link here** button.

### Tab 2 · Orphan work
- Summary: orphan FTE, share of plan, project count, and a by-org breakdown.
- One card per project: org, FTE, last signal, Juno's best match with confidence, or **NEEDS CLARIFICATION** when there is no candidate.
- Actions: **Link to [priority]** (one click) and **Flag for review**. No "cut" action exists; that is a leadership call.

### Tab 3 · Uncovered priorities
- Cards for priorities that are uncovered or thin, worst first.
- Each shows actual vs target, owner, Juno's read, what Juno found so far (inferred links and orphan candidates), the decision for the owner, and **Open evidence**.

### Confirmation queue (PM touchpoint)
- One question per inferred link: "Does [project] support [priority]?" with a confidence pill and **Yes / No**.
- Rejecting a link turns the project into an orphan flagged NEEDS CLARIFICATION.

## Rules and thresholds

| Status | Share of linked effort vs target |
|---|---|
| Uncovered | under 25% of target |
| Thin | 25% to under 85% |
| On track | 85% to 125% |
| Concentrated | over 125% |

- Share is calculated on **linked** effort (FTE with a priority link).
- Inferred links count toward coverage and are visually distinct until confirmed.
- Every interaction recalculates all numbers on the page.

## Juno behavior encoded in the design

Taken from the Juno skill file:

- Advisor, not decision-maker. It never changes roadmaps, reassigns work, or merges or closes records. It recommends.
- Facts (sourced) are kept separate from Juno's interpretation.
- Every link shows a confidence rating with a reason.
- Ambiguous items are marked NEEDS CLARIFICATION rather than guessed.
- Each priority carries an explicit "decision needed" for a named human owner.

## Sample data

- 6 priorities: Win the enterprise, Make data trustworthy, Meet the enterprise governance bar, Ship AI-assisted analytics, Cut time-to-value to 7 days, Improve gross margin.
- 22 linked projects and 7 orphan projects, 114 FTE total (79% aligned).
- Starting story: AI analytics is concentrated (about double target), governance and margin are thin, time-to-value is uncovered, and two AI projects look like the same initiative.
- Project IDs and source references (Jira, Notion, Slack, roadmap deck) are invented placeholders.

## Prototype limits

- No real integrations or persistence. State resets on reload.
- "Copy slide snapshot" shows a message only.
- Dark mode and role-based access are not designed.

## Open questions

- Should thresholds and priority targets be configurable per company?
- Should effort be split across multiple priorities per project, or stay one primary link?
- Who can confirm a link: the project owner, any PM on the team, or the org lead?
- What does a rejected link need to record so Juno does not re-suggest it?
