# Demo script (about 4 minutes)

A walk-through for showing specrag live. Every output quoted here was produced by the real system
on 2026-12-26 (`llama3.1:8b` through Ollama, hybrid search, k=5). The model's wording can differ
slightly on another machine, so say "something like" and point at the citations, not the exact words.

## Before you start

1. Ollama is running and `llama3.1:8b` is pulled.
2. `.venv\Scripts\specrag serve 38.300 --version j50`, then open http://127.0.0.1:8000/.
3. Ask one throw-away question first. The first answer is slow (about 10 to 20 s) because the
   embedding model and the answer model are loading; later ones take about 4 s.

## 1. What it is (20 seconds)

"This answers questions about one 3GPP spec, TS 38.300 version j50 (Release 19), and every claim has
to cite the section it came from. If the sections it was given do not contain the answer, it must
say so instead of guessing."

Point at the header: the spec and version come from the running server.

## 2. A question it answers (60 seconds)

Type: **How long does the UE keep a Successful PSCell Addition/Change Report?**

Result seen: "The UE stores the Successful PSCell Addition/Change Report (SPR) until the SPR is
fetched by the network or for 48 hours after the SPR is recorded. [§15.5.2.8]"

- Click the `§15.5.2.8` marker: the section opens on the right and is highlighted. Read the sentence
  in the spec text and compare it with the answer. This is the point of the project: you can check it.
- Point at the line under the answer: model, time, 1 section cited, 5 retrieved.
- The other four retrieved sections have no "cited" mark: they were found but not used.

## 3. A question it must refuse (45 seconds)

Type: **What is the maximum download speed of 5G NR?**

Result seen: `NOT FOUND IN THE PROVIDED SECTIONS`, and the five sections it was given (References,
Overview, Abbreviations and others) are what the search found; the model judged that none of them
answers the question.

"A wrong number here would look just as confident as a right one. A refusal is the safe failure."

## 4. A question where it is only half right (60 seconds)

Type: **How does a phone save battery when it has no data to receive for a while?**

Result seen: a correct first part (DRX: the on-duration and inactivity-timer, cited to `§11`), then a
second paragraph about logging L1 measurements for network-side data collection, cited to
`§22.5.1`, which the model itself says is "not directly related to battery saving".

Be upfront about it: the first part is right and checkable; the second is padding. It is also a
paraphrase question (no "DRX" in it), the kind of question search finds least reliably (held-out
paraphrase hit@10: 13 of 20). The citation check does not catch this: the section was given to the
model, so the citation is "valid", but it does not support an answer to the question.

## 5. Search only (30 seconds)

Click **Search only** for the same question. It shows the sections with scores in about 20 ms and
does not call the model, so you can see how much of the wait is search (almost none) and how much
is the model (nearly all of it).

## 6. The numbers to quote (45 seconds)

All in the README, with their caveats:

- Search finds the right section in the top 10 for 116 of 126 test questions (92%), and 33 of 40 on
  a held-out set written afterwards (82%). Paraphrased questions are the weak spot.
- With the 5 sections the model gets, 97 of 126 answers were labelled correct, 6 partial, 4 wrong
  and 19 refused. The labels were written by Claude, one labeller, not blind. Say so.
- The model never cited a section it was not given (0 of 126).
- Median 3.76 s per answer on a laptop GPU; search is 17 ms.
- Nothing I tried (smaller chunks, two other embedding models, k=3 or 8, prompt changes) was shown
  to beat the baseline, so the baseline stayed.

## Questions you may get

- **Why not a bigger model or a reranker?** Not tried. The README lists them as ideas, not results.
- **How do you know the answers are right?** I read all 126 against the spec; the labels are in
  `testset/`. The honest limit is one labeller.
- **Is it an agent?** No. It is retrieval-augmented question answering with checked citations.
- **Can I deploy it?** It has no login and is meant for localhost. See the API section of the README.
