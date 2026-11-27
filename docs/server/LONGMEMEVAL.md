# LongMemEval retrieval

LongMemEval (Wu et al., ICLR 2025, MIT licence) gives each question a chat history in which one or more sessions,
and turns within them, are labelled as holding the answer. This measures **retrieval only**: does the server rank the
labelled session or turn near the top. The paper's headline score is answer accuracy with GPT-4o as reader and judge,
which is not run here.

Scored by `tools/LongMemEval.java`, a reproduction of the benchmark's `src/retrieval` code: a session document is the
session's user turns; a turn document is one user turn; abstention questions and questions with no labelled user turn
are skipped (419 of 500 scored); recall_any, recall_all and NDCG at k.

```
java -Duser.timezone=UTC --add-modules jdk.incubator.vector -cp <engine + embed + jackson> \
  tools/LongMemEval.java longmemeval_s_cleaned.json <granite-model-dir> report.txt 3
```

The dataset's dates carry no zone; `-Duser.timezone=UTC` makes the day boundaries of "yesterday" or "two weeks ago"
the same on every machine.

## LongMemEval_S, 2026-11-27

About 50 sessions per question. Embedder `granite-embedding-30m-english` (30M parameters) for every arm. Embedding
took 55 minutes on 3 CPU threads at low priority; scoring from the embedding cache takes seconds.

- **bm25**: BM25 (k1 1.5, b 0.75) over every word of the question; the paper's lexical baseline, with this engine's
  tokeniser rather than the paper's.
- **dense**: plain cosine between the question and each document.
- **neonmem**: what the server does with the question: centred dense, BM25 fusion, one slot each for the best lexical
  and the best dense match, decay-weighted candidates, and a question about a time window ranked inside that window.
  Each document is dated by its session, the question asked on its own date.
- **undated**: the same ranking with every date equal and no window, so time plays no part.

| Level | Retriever | recall_any@5 | recall_all@5 | NDCG@5 | recall_any@10 | NDCG@10 | recall_any@1 |
|---|---|---|---|---|---|---|---|
| session | bm25 | 0.943 | 0.821 | 0.856 | 0.967 | 0.873 | 0.809 |
| session | dense | 0.945 | 0.828 | 0.849 | 0.974 | 0.872 | 0.804 |
| session | neonmem | **0.976** | **0.881** | **0.891** | **0.988** | **0.904** | 0.811 |
| session | undated | 0.967 | 0.869 | 0.882 | 0.981 | 0.894 | 0.809 |
| turn | bm25 | 0.821 | 0.597 | 0.632 | 0.881 | 0.667 | 0.556 |
| turn | dense | 0.838 | 0.544 | 0.580 | 0.921 | 0.636 | 0.446 |
| turn | neonmem | 0.881 | **0.659** | **0.674** | 0.921 | **0.707** | **0.580** |
| turn | undated | **0.883** | 0.654 | 0.674 | **0.928** | 0.706 | 0.580 |

recall_any@5 by question type, session | turn:

| Type | n | bm25 | dense | neonmem |
|---|---|---|---|---|
| single-session-user | 64 | 1.000 \| 0.922 | 0.891 \| 0.859 | **1.000 \| 0.953** |
| temporal-reasoning | 127 | 0.913 \| 0.795 | 0.913 \| 0.701 | **0.961 \| 0.850** |
| knowledge-update | 72 | 1.000 \| 0.958 | 1.000 \| 0.958 | 1.000 \| **0.972** |
| multi-session | 121 | 0.959 \| 0.810 | **0.983 \| 0.893** | 0.975 \| 0.876 |
| single-session-preference | 30 | 0.733 \| 0.467 | 0.900 \| **0.833** | **0.933** \| 0.633 |
| single-session-assistant | 5 | 1.000 \| 0.600 | 1.000 \| 1.000 | 1.000 \| 1.000 |

## What it says

- The ranking earns its keep at turn level, where the evidence is one sentence among about 500: the right turn first
  58% of the time against 45% for plain cosine and 56% for BM25, NDCG@5 0.674 against 0.580 and 0.632.
- At session level, with about 50 candidates, cosine and BM25 each find the session in the top 5 for 94% of
  questions; the ranking takes that to 97.6%.
- **Time counts only through the window.** Decay weights candidates by age, and in a 50-session history every session
  survives into the candidate pool regardless, so decay alone changes nothing (before the window, dated and undated
  were equal to the third decimal everywhere). The binder gives 33 of the 419 questions a window ("in the past two
  months", "two weeks ago"); ranking those inside it took temporal-reasoning session recall@5 from 0.921 to 0.961.
  Most temporal-reasoning questions ask how many days passed between two events, which needs the dates shown to the
  reader rather than a window.
- **The window is a filter**, so it can lose: recall_any@50 at session level is 0.993 rather than 1.000, and
  multi-session 0.975 rather than 0.983, where the window held fewer sessions than the question needed or the
  question's wording ("last week", answered by a session ten days back) does not match its dates.
- **Preference questions remain the weak case at turn level** (0.633 against 0.833 for cosine). "Can you suggest
  accessories for my photography setup" is answered by a turn about a Sony 24-70mm lens: no shared words, and the turns
  that do share "suggest" and "setup" are ranked by both channels and fused above it. The slot for the best dense match
  recovers the cases where it is the first by meaning; where it is second to fourth, fusion still outranks it.

## Changes this benchmark produced

Each measured on the whole of LongMemEval_S before it went in, and no worse in any question type at recall@5:

1. **A slot for the closest in meaning.** Rank fusion rewards agreement, so a document only the dense channel finds
   can never outrank documents both channels find. The best dense match now keeps the slot before the lexical one when
   fusion drops it (from k = 5). Session recall@5 0.945 to 0.967, turn 0.869 to 0.881, preference session-level 0.833
   to 0.933, multi-session 0.959 to 0.983. Weighting the lexical channel down instead, at 0.5 or by whether the
   question names a rare word, gained nothing further.
2. **Ranking inside a time window** instead of filtering the first k after. The server asked for the first k of the
   whole brain and then dropped what fell outside the window, so a temporal question came back with fewer than k
   memories, often none. On the 33 questions with a window: session recall@5 0.727 to 0.848, recall_all@5 0.424 to
   0.576.
3. **Two binder misreadings**: "since I started three weeks ago" is a range up to now, not the days around then, and
   "before today" is no window rather than today.

## LongMemEval_M, 2026-11-27

About 500 sessions per question, the paper's retrieval setting. 298,571 distinct texts embedded in 2 hours 8 minutes on
3 threads at below-normal priority (a quarter of a 12-thread machine); same embedder and arms as above.

| Level | Retriever | recall_any@5 | recall_all@5 | NDCG@5 | recall_any@10 | NDCG@10 | recall_any@1 |
|---|---|---|---|---|---|---|---|
| session | bm25 | 0.883 | **0.706** | **0.745** | 0.919 | **0.766** | 0.695 |
| session | dense | 0.811 | 0.568 | 0.615 | 0.871 | 0.650 | 0.539 |
| session | neonmem | **0.900** | 0.685 | 0.724 | **0.928** | 0.749 | 0.692 |
| turn | bm25 | 0.742 | **0.518** | **0.556** | 0.785 | **0.579** | 0.482 |
| turn | dense | 0.675 | 0.358 | 0.421 | 0.776 | 0.463 | 0.294 |
| turn | neonmem | **0.785** | 0.453 | 0.511 | **0.854** | 0.557 | **0.496** |

- Neonmem finds an answer in the top 5 more often than either baseline, at both levels, and is well above plain cosine
  everywhere.
- **BM25 is better at finding all the evidence and at ordering it** (recall_all@5 and NDCG@5), which it was not on
  S. The likely cause: neonmem re-ranks only the first 60 candidates of the 30M embedder's cosine, and on a haystack ten
  times larger the evidence more often falls outside them, while BM25 scores every document. Deeper candidates, or
  BM25 candidates added to the pool, is the first thing to measure after 1.0.
- With a time window, temporal-reasoning session recall@5 is 0.882 against 0.850 undated.

## Not comparable to the paper's numbers

The paper's retrieval tables are on LongMemEval_M and report Stella V5 (1.5B parameters) at session-level recall@5
0.706 and turn-level 0.582. The M run above is on the same data, but which of recall_any and recall_all the paper's
"recall@5" is has not been checked against its code, so the numbers are not set side by side here.
