
Part | Time | Decisions still open
-- | -- | --
LLM wrapper (do first) | 1 h | Provider and model
Planner | 1–2 h | How to judge “no topic”; filter or rank by citations
Retriever | 3–5 h | Which APIs; ranking; PDF library; school login (licence check)
Clusterer | 4–6 h | Embedding model; what to embed; outliers; confirm 0.7
Grading agent | 2–3 h | Same or different model; after a failed redo, warn or ask the user
Connection finder | 3–5 h | Which pairs to compare; connection types; between-cluster method
Gap finder | 3–5 h | Similarity range; coverage check yes/no
Zetaris + Meterless | 4–8 h | Depends on their docs; the biggest unknown
Front end | 6–10 h | Stack; how the paper map looks

Provider and model: 
- provider / ai gateway: nightshift by Meterless: every agent sents its LLM calls there, nightshift forwards them to the actual model.
- model: Nemotron 3.5 super vl, reasons:
  - speed: use only 12b params per token, so it answers faster than its size suggests.
  - context: super's window is larger than token reqruied for this project (262k tokens)
  - quality: nvidia built it for agentic reasoning, which suits for finding conenctions and gaps.
- one capable model to get a baseline that works, then -> cheaper, faster model later in the optimisation stage.
- possible second model: grading agent (critic)
