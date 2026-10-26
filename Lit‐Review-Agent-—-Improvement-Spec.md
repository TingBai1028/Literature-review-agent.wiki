<p>26 Oct 2026</p>
<h2>Summary</h2>
<p>The 26 Oct review raised 11 points that group into eight change areas, A to H. Each section below states requirements (IDs like C2) and a "Done when" check the coding agent can implement against.</p>
<p>Current pipeline: planner → retriever → clusterer → connection finder → gap finder → frontend map. Submissions close 27 Oct 23:45 UTC (28 Oct 10:45 Sydney), so the priorities below are proposals for the team to confirm.</p>

ID | Change area | Meeting points | Pipeline stage | Priority | Status
-- | -- | -- | -- | -- | --
A | Live progress shown on the map | 1 | All agents + frontend | P1 | Not started
B | Agent transparency (harness engineering) | 2 | All agents | P0 | Not started
C | Cluster roles: main, foundation, side | 3, 8, 11 | Clusterer | P0 | Not started
D | Paper-to-paper edges with readable reasons | 4, 10 | Connection finder | P0 | Not started
E | Two final graphs, delivered in stages | 5 | Connection finder, gap finder, frontend | P0 | Not started
F | Fast/Pro modes, ranking, backup pool, refresh | 6, 9, 11 | Retriever + frontend | P1 | Not started
G | Free-form layout like Connected Papers | 7 | Frontend | P1 | Not started
H | Full-PDF vs metadata analysis per cluster | 11 | Clusterer, gap finder | P2 | Not started


<ul>
<li><strong>G1 — No grid slots.</strong> Remove any row/column or matrix placement of clusters. Positions come only from the simulation.</li>
<li><strong>G2 — Forces (starting point):</strong> link force weighted by edge similarity, charge repulsion between all nodes, collision by node radius, and a weak pull towards each cluster's centroid so clusters hold together without becoming boxes.</li>
<li><strong>G3 — Cluster shapes.</strong> Draw each cluster as a soft hull behind its nodes with the label near its centroid; the main cluster is visually emphasised.</li>
<li><strong>G4 — Stable layout.</strong> Use a fixed random seed and keep existing positions on refresh (F5), so only swapped papers move.</li>
</ul>
<p>Sources: <a href="https://lesswrong.com/posts/kjQXzkTGuixoJtQnq">creators' launch post</a>, <a href="https://blog-sc.hku.hk/?p=732">HKU library guide</a>.</p>
<p><strong>Done when:</strong> looking at the final graph, nobody can point out rows or columns, and the main cluster is the first thing the eye lands on.</p>
<h2>H. Full-PDF vs metadata analysis per cluster</h2>
<p>Read full PDFs only for the main and foundation clusters, and represent every other cluster by a compact metadata card; this cuts working memory (context size) and run time.</p>
<ul>
<li><strong>H1 — Full PDF</strong> for papers in the main cluster and the foundation cluster(s).</li>
<li><strong>H2 — Metadata only</strong> for side clusters: title, abstract, year, venue, citation count, reference list, keywords.</li>
<li><strong>H3 — Cluster card.</strong> Each cluster is summarised once into a card, and downstream agents receive cards instead of raw paper text:</li>
</ul>
<pre><code class="language-json">{
  "cluster_id": "c3",
  "role": "main | foundation | side",
  "label": "Contrastive pre-training for medical imaging",
  "rationale": "One sentence on why these papers belong together",
  "paper_ids": ["p12", "p40", "p51"],
  "year_range": [2019, 2025],
  "citations": { "median": 140, "max": 2100 },
  "keywords": ["contrastive learning", "radiology"],
  "summary": "3-5 sentences; built from full text for main/foundation, from metadata for side",
  "analysis_depth": "full_pdf | metadata"
}
</code></pre>
<ul>
<li><strong>H4 — Gap finder inputs.</strong> The gap finder reads all cluster cards plus the full-text findings of the main and foundation clusters.</li>
<li><strong>H5 — Optional escalation (proposed).</strong> If a side cluster turns out to be central to a gap, the agent may fetch full PDFs for its top 3 papers, within a capped budget, and logs that it did so.</li>
</ul>
<p><strong>Done when:</strong> no side-cluster PDF is downloaded unless H5 escalation is logged, and the gap finder runs on cluster cards rather than raw paper text.</p>
<h2>Open questions and build order</h2>
<p>Seven decisions are still open; the coding agent should use the stated default until the team confirms otherwise.</p>
<ul>
<li>[ ] Pro target: the meeting said 1,000 papers for "ultra", but ultra is being removed. Default: 1,000 for Pro.</li>
<li>[ ] "0 reference": zero references (empty bibliography) or zero citations? Default: zero references.</li>
<li>[ ] How many papers the graph shows per mode. Default: about 50, in line with Connected Papers.</li>
<li>[ ] Refresh: which papers stay fixed and how many swap per click. Default: main and foundation stay; side-cluster papers swap.</li>
<li>[ ] Foundation cluster size and minimum side-cluster size. Default: foundation 3–10, side clusters at least 3 papers.</li>
<li>[ ] Citation weight $w$ in the F2 score. Default: 0.7.</li>
<li>[ ] Progress transport for A1. Default: whatever the backend already uses; otherwise SSE.</li>
</ul>
<p>Proposed build order, given the 27 Oct 23:45 UTC deadline:</p>
<ol>
<li>C and D: correct clusters and explained paper edges.</li>
<li>E: emit Graph 1 early, then Graph 2.</li>
<li>B1–B3 together with A1: one event stream for traces and progress.</li>
<li>F: modes, citation ranking, backup pool, refresh.</li>
<li>G: force-directed layout.</li>
<li>A2–A4 and B4–B6: live map animation and the reasoning panel.</li>
<li>H: cluster cards and selective full-PDF reading.</li>
</ol></body></html># Lit-Review Agent — Improvement Spec

26 Oct 2026 · Ting

## Summary

The 26 Oct review raised 11 points that group into eight change areas, A to H. Each section below states requirements (IDs like C2) and a "Done when" check the coding agent can implement against.

Current pipeline: planner → retriever → clusterer → connection finder → gap finder → frontend map. Submissions close 27 Oct 23:45 UTC (28 Oct 10:45 Sydney), so the priorities below are proposals for the team to confirm.

| ID | Change area | Meeting points | Pipeline stage | Priority | Status |
| --- | --- | --- | --- | --- | --- |
| A | Live progress shown on the map | 1 | All agents + frontend | P1 | Not started |
| B | Agent transparency (harness engineering) | 2 | All agents | P0 | Not started |
| C | Cluster roles: main, foundation, side | 3, 8, 11 | Clusterer | P0 | Not started |
| D | Paper-to-paper edges with readable reasons | 4, 10 | Connection finder | P0 | Not started |
| E | Two final graphs, delivered in stages | 5 | Connection finder, gap finder, frontend | P0 | Not started |
| F | Fast/Pro modes, ranking, backup pool, refresh | 6, 9, 11 | Retriever + frontend | P1 | Not started |
| G | Free-form layout like Connected Papers | 7 | Frontend | P1 | Not started |
| H | Full-PDF vs metadata analysis per cluster | 11 | Clusterer, gap finder | P2 | Not started |

B, C, D and E are marked P0 because they decide whether results are correct and explainable, which is what Track 02 is judged on.

## A. Live progress on the map

The map should build itself in front of the user while the agents work, instead of showing a spinner until the final graph is ready. Think of it as watching the agents' chain of thought, drawn on the map rather than written as text.

- **A1 — Progress event stream.** Every agent emits events to the frontend (SSE or WebSocket, whichever the backend already uses). One event shape for all agents:

```json
{
  "run_id": "r_123",
  "seq": 42,
  "ts": "2026-10-26T08:00:00Z",
  "agent": "clusterer",
  "phase": "start | step | partial_result | done | error",
  "message": "Grouped 312 papers into 7 candidate clusters",
  "payload": { "clusters": [ { "id": "c1", "paper_ids": ["p1", "p9"] } ] }
}
```

- **A2 — Draw each stage as it happens:**
  - Retriever: paper nodes fade in as they are fetched, with a counter such as "184 / 300 papers".
  - Clusterer: nodes drift towards their group; soft cluster outlines appear, then get labels once named.
  - Connection finder: edges draw in one at a time; hovering a new edge shows its reason (see D).
  - Gap finder: gap markers appear on Graph 2 (see E).
- **A3 — Activity feed.** A side panel shows each event's `message` in plain text, newest at the bottom. This is the same stream B uses for reasoning, so build it once.
- **A4 — Partial results are usable.** Users can pan, zoom and click nodes before the run finishes.

**Done when:** a user who starts a run sees papers appear on the map within seconds and can tell which agent is working at every moment.

## B. Agent transparency (harness engineering)

Each agent's inner workflow must be written down step by step and shown to the user as a readable reasoning trace; a prompt or a one-line summary is not enough. This is the core of Track 02, "The Agent That Can Explain Why".

- **B1 — Inner-workflow spec per agent.** One file per agent at `docs/agents/<agent>.md`, using the 8-line Agent Loop Spec from the Day 4 check-in:

```markdown
# <agent name>
1. Goal:
2. Plan (<= 5 steps): [step 1] [step 2] [step 3] [step 4] [step 5]
3. Tools: name -> inputs -> output -> fail mode
4. Memory kept: scratchpad / decisions / reusable notes
5. Rubric (0-3 x 3): accuracy, appropriateness, actionability
6. Stop conditions: e.g. score < 7/9 -> ask human / retry once
7. Run log fields: step, decision, result, next, why
8. Guardrails: max steps, max tool calls, hard stops
```

- **B2 — Label every step as code or LLM.** The spec and the trace say which steps are deterministic (embedding, clustering algorithm, sorting) and which are model calls, so nothing is ambiguous.
- **B3 — Run log per step.** Each step writes `step, decision, result, next, why` and sends it as an A1 event. One stream feeds both the map animation and the reasoning text.
- **B4 — Reasoning panel for users.** A collapsible panel per agent shows the trace in plain sentences, for example: "Chose 'Diffusion models for protein design' as the main cluster because it scored highest for topic relevance." Raw JSON sits behind a "details" toggle.
- **B5 — Show failures and retries.** A critic rejection, a retry or a fallback appears in the trace instead of being hidden; judges reward critique, retries and recovery.
- **B6 — Provenance on every map element.** Clicking any paper, edge, cluster or gap shows which agent created it and why.

**Done when:** each agent has a filled spec file, and a user can click anything on the final map and read why it is there.

## C. Cluster roles: main, foundation, side

Every run must produce exactly one main cluster, at least one foundation cluster and some side clusters; a run with zero main clusters is an error, never a valid result.

| Role | Definition | Count per run | Analysis depth (see H) |
| --- | --- | --- | --- |
| Main | The cluster most related to the user's topic, ranked by relevance. Not "the papers that directly answer the question". Roughly 5–10 closely similar papers. | Exactly 1 | Full PDF |
| Foundation (classic work) | Older, highly cited papers the topic and the main cluster build on. | At least 1 | Full PDF |
| Side | Other meaningful clusters related to the topic. | The rest | Metadata only |

- **C1 — Pick the main cluster by relevance.** Score every cluster against the planner's topic statement (for example, mean embedding similarity of its papers plus an LLM relevance check) and take the highest. Do not use "does it directly answer the question" as the test.
- **C2 — Main cluster size 5–10.** If the best cluster is larger, keep its 10 most relevant papers in it; if smaller, pull in the next most relevant papers until it has 5.
- **C3 — No-zero fallback.** If no cluster passes, build the main cluster from the top 5–10 most relevant papers overall and log the fallback in the trace (B5).
- **C4 — Find foundation work.** Candidates are papers that are highly cited, older than most of the set, and cited by main-cluster papers. Group them into a foundation cluster.
- **C5 — Every cluster must be meaningful.** Each cluster gets a label and a one-sentence rationale; clusters that fail this are merged or dropped, and the decision is logged.

**Done when:** every run shows one labelled main cluster of 5–10 papers, at least one foundation cluster, and a written reason for why the main cluster was chosen.

## D. Paper-to-paper edges with readable reasons

Edges link papers, never clusters, and every edge carries a sentence a human can read to understand why the two papers are linked; the similarity number alone is not enough.

- **D1 — Papers only.** Remove any cluster-to-cluster edges. How clusters relate is visible from the paper edges that cross between them.
- **D2 — Edge object.** Each edge stores a short reason, an optional longer one, and the evidence it rests on:

```json
{
  "source": "p12",
  "target": "p40",
  "type": "extends",
  "similarity": 0.82,
  "reason_short": "p40 applies p12's contrastive pre-training to medical images.",
  "reason_long": "Both papers ... (2-4 sentences)",
  "evidence": ["shared method: contrastive loss", "p40 cites p12"]
}
```

- **D3 — Relation types (proposed):** builds on / extends, same method in a different domain, same problem with a different method, benchmarks or compares against, directly cites. Contradiction stays out, as agreed earlier.
- **D4 — Grounded reasons only.** A reason must point to something concrete in both papers (a method, dataset, claim or citation). Generic reasons such as "both are about machine learning" are rejected by a critic check and regenerated once.
- **D5 — UI.** Hovering an edge shows `reason_short`; clicking shows `reason_long`, the evidence and the similarity score, in that order.

**Done when:** no edge in either graph lacks a reason, and no edge connects two clusters.

## E. Two final graphs, delivered in stages

A run ends with two graphs: Graph 1 (clusters + paper connections) is shown as soon as the connection finder finishes, and Graph 2 (clusters + gaps) follows when the gap finder finishes.

```mermaid
flowchart LR
    ES["Event stream: progress to live map + reasoning panel (A, B)"]
    P[Planner] --> R[Retriever] --> C[Clusterer] --> CF[Connection finder] --> GF[Gap finder]
    R --> BP["Backup pool<br/>next-best papers for refresh"]
    C --> CR["Cluster roles<br/>main, foundation, side"]
    CF --> G1["Graph 1 — shown FIRST<br/>clusters + edges"]
    GF --> G2["Graph 2 — shown second<br/>clusters + gaps"]
    P -.-> ES
    R -.-> ES
    C -.-> ES
    CF -.-> ES
    GF -.-> ES
```

Graph 1 goes to the user the moment the connection finder finishes; the gap finder keeps running and adds Graph 2 afterwards.

| Graph | Shows | Produced by | Shown to user |
| --- | --- | --- | --- |
| Graph 1 | Clusters + paper-to-paper edges with reasons | Connection finder | Immediately when connections are done |
| Graph 2 | Clusters + research gaps | Gap finder | When gaps are done |

- **E1 — Order is fixed:** connections first, then gaps. The gap finder may use Graph 1's edges as input.
- **E2 — Do not wait.** Push Graph 1 to the frontend the moment it is ready; the gap finder keeps running in the background with its progress in the activity feed (A3).
- **E3 — Same positions.** Graph 2 reuses Graph 1's node positions so users can switch between them with a toggle or tabs and keep their bearings.
- **E4 — Gaps are explained.** Each gap marker has a sentence saying what is missing and which papers or clusters it sits between, with the same provenance rule as B6.

**Done when:** Graph 1 is clickable while Graph 2 is still being generated, and toggling between them does not move any paper.

## F. Fast/Pro modes, ranking, backup pool and refresh

Replace the four effort levels with two modes, retrieve widely, rank by relevance and citations, show only the best papers on the graph, and keep the rest in a backup pool that the refresh button swaps in.

| Mode | Sits between (old levels) | Retrieval target (soft) | Graph shows |
| --- | --- | --- | --- |
| Fast | Normal ≤ Fast | At least 300 papers | Only the most relevant subset (size open, see last section) |
| Pro | Pro ≤ Ultra | About 1,000 papers | Only the most relevant subset |

Old order to respect: normal ≤ fast ≤ pro ≤ ultra in thoroughness.

- **F1 — Soft targets.** 300 and 1,000 are goals, not hard cutoffs. If the retriever falls short, it logs the actual count and why (B3).
- **F2 — Rank with citations.** Highly cited papers move to the top of every ranked list. Proposed score, with relevance $r \in [0, 1]$, citation count $c$, and weight $w$ tuned by the team:

$$
\text{score} = w \cdot r + (1 - w) \cdot \frac{\log(1 + c)}{\log(1 + c_{\max})}
$$

- **F3 — Zero-reference papers are backup only.** Papers with 0 references go straight to the backup pool and are never used as a main source.
- **F4 — Quality over quantity.** The graph shows only the best-ranked papers; everything else goes into a ranked backup pool stored with the run.
- **F5 — Refresh swaps papers.** Clicking refresh replaces the currently shown papers with the next-best papers from the backup pool; swapped-out papers return to the pool. Proposed: main and foundation papers stay fixed, side-cluster papers swap.
- **F6 — Reuse the existing refresh.** Before changing anything, read the current refresh implementation and extend it to pull from the backup pool rather than rewriting it.

**Done when:** Fast mode retrieves about 300 papers, the graph shows a smaller best-ranked set, and refresh shows different papers without re-running the pipeline.

## G. Free-form layout like Connected Papers

The current graph places clusters on a visible grid of rows and columns; switch to a force-directed layout so similar papers settle near each other and clusters look organic, as Connected Papers does.

What Connected Papers does, to copy as closely as practical:

| Visual element | Connected Papers | Our version |
| --- | --- | --- |
| Layout | Force-directed: similar papers pull together, others push apart | Same, e.g. d3-force |
| Node size | Citation count | Citation count (log-scaled) |
| Node colour | Publication year, darker = more recent | Same, or tint by cluster role with year as shade |
| Edges and distance | Stronger similarity = shorter, stronger line | Edge length shrinks as similarity grows |
| Paper count | Picks a few dozen papers from a much larger candidate set | Shown set from F4 |
| Seminal papers | "Prior works" list of common ancestors | Our foundation cluster (C4) |

- **G1 — No grid slots.** Remove any row/column or matrix placement of clusters. Positions come only from the simulation.
- **G2 — Forces (starting point):** link force weighted by edge similarity, charge repulsion between all nodes, collision by node radius, and a weak pull towards each cluster's centroid so clusters hold together without becoming boxes.
- **G3 — Cluster shapes.** Draw each cluster as a soft hull behind its nodes with the label near its centroid; the main cluster is visually emphasised.
- **G4 — Stable layout.** Use a fixed random seed and keep existing positions on refresh (F5), so only swapped papers move.

Sources: [[creators' launch post](https://lesswrong.com/posts/kjQXzkTGuixoJtQnq)](https://lesswrong.com/posts/kjQXzkTGuixoJtQnq), [[HKU library guide](https://blog-sc.hku.hk/?p=732)](https://blog-sc.hku.hk/?p=732).

**Done when:** looking at the final graph, nobody can point out rows or columns, and the main cluster is the first thing the eye lands on.

## H. Full-PDF vs metadata analysis per cluster

Read full PDFs only for the main and foundation clusters, and represent every other cluster by a compact metadata card; this cuts working memory (context size) and run time.

- **H1 — Full PDF** for papers in the main cluster and the foundation cluster(s).
- **H2 — Metadata only** for side clusters: title, abstract, year, venue, citation count, reference list, keywords.
- **H3 — Cluster card.** Each cluster is summarised once into a card, and downstream agents receive cards instead of raw paper text:

```json
{
  "cluster_id": "c3",
  "role": "main | foundation | side",
  "label": "Contrastive pre-training for medical imaging",
  "rationale": "One sentence on why these papers belong together",
  "paper_ids": ["p12", "p40", "p51"],
  "year_range": [2019, 2025],
  "citations": { "median": 140, "max": 2100 },
  "keywords": ["contrastive learning", "radiology"],
  "summary": "3-5 sentences; built from full text for main/foundation, from metadata for side",
  "analysis_depth": "full_pdf | metadata"
}
```

- **H4 — Gap finder inputs.** The gap finder reads all cluster cards plus the full-text findings of the main and foundation clusters.
- **H5 — Optional escalation (proposed).** If a side cluster turns out to be central to a gap, the agent may fetch full PDFs for its top 3 papers, within a capped budget, and logs that it did so.

**Done when:** no side-cluster PDF is downloaded unless H5 escalation is logged, and the gap finder runs on cluster cards rather than raw paper text.

## Open questions and build order

Seven decisions are still open; the coding agent should use the stated default until the team confirms otherwise.

- [ ] Pro target: the meeting said 1,000 papers for "ultra", but ultra is being removed. Default: 1,000 for Pro.
- [ ] "0 reference": zero references (empty bibliography) or zero citations? Default: zero references.
- [ ] How many papers the graph shows per mode. Default: about 50, in line with Connected Papers.
- [ ] Refresh: which papers stay fixed and how many swap per click. Default: main and foundation stay; side-cluster papers swap.
- [ ] Foundation cluster size and minimum side-cluster size. Default: foundation 3–10, side clusters at least 3 papers.
- [ ] Citation weight $w$ in the F2 score. Default: 0.7.
- [ ] Progress transport for A1. Default: whatever the backend already uses; otherwise SSE.

Proposed build order, given the 27 Oct 23:45 UTC deadline:

1. C and D: correct clusters and explained paper edges.
2. E: emit Graph 1 early, then Graph 2.
3. B1–B3 together with A1: one event stream for traces and progress.
4. F: modes, citation ranking, backup pool, refresh.
5. G: force-directed layout.
6. A2–A4 and B4–B6: live map animation and the reasoning panel.
7. H: cluster cards and selective full-PDF reading.