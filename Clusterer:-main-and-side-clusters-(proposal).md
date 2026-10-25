**Status:** proposal, not built yet (25 Oct 2026)

### Idea
Shape the map around the user's question: one **main cluster** with the papers that answer it directly, and **side clusters** for supporting work (foundations, extensions, experiments and benchmarks).

### Design
1. **Main cluster:** papers most similar to the research question (paper embedding vs. question embedding, threshold in `config.py`).
2. **Side clusters:** the remaining papers, grouped by topic as today (average linkage). The labeller then tags each side cluster with a role: foundation, extension, experiment/benchmark, application or other.
3. **No overlap:** every paper is in exactly one cluster.
4. **Paper details on the map:** clicking a paper shows its keywords and the other clusters it nearly fits ("also related to C2", with the similarity score).
5. **Regenerate with second choices:** we store each paper's runner-up cluster. If the user isn't happy with the clusters, they can regenerate, and papers near a boundary move to their runner-up.
   - Reused: papers, embeddings, similarity matrix, and labels/connections/gaps of clusters that didn't change.
   - Re-run: labeller, Connection finder and Gap finder, for changed clusters only.

### Why papers have a runner-up
Average linkage merges greedily: a paper joins the group it's most similar to at that moment. After later merges, another cluster may fit it as well or better. The runner-up comes from each paper's final average similarity to every cluster.

### Still to decide
- **Roles aren't similarity:** foundation papers on different topics don't embed close together, so roles are labels on topic clusters (from the LLM, backed by year and citation count), not the grouping itself.
- **Grader:** the "largest cluster > 40%" rule would flag the main cluster. Exempt it or give it its own cap.
- **Regenerate scope:** move every paper below a margin automatically, or let the user pick papers on the map.
- **Cache:** Nightshift replays similar messages, so a regenerate uses its own cache partition (e.g. `litagent-<run_id>-r1`) and our own cache for unchanged clusters.
- **No blocking:** regenerate is triggered by the user through the API. It never waits for keyboard input, so judge runs don't stall.
