# rag-demo — learning project status

## What this project is

A guided learning exercise: a small LangChain LCEL RAG app built from the 3 data files
and local `all-MiniLM-L6-v2` embedding model reused from a prior take-home project
(`/Users/sinclairmacbook/code_b/ai-engineer-coding-task-uk`). The goal is to internalise
`RunnableSequence` / `RunnableParallel` / `RunnablePassthrough` / `RunnableLambda` by
building a real retriever to replace a fake one seen in `/Users/sinclairmacbook/code/langc-course/chains_v1.py`.

**Full original plan** (phases, architecture rationale, file layout, what's out of scope):
`/Users/sinclairmacbook/.claude/plans/elegant-stargazing-kay.md`

## IMPORTANT — standing instruction: keep this file current

The user works in short, irregular sessions (roughly one step per day) and may close
the machine without warning. **Update this file's progress-checklist and "Session log"
sections immediately after each step/chapter is completed** — don't wait to be asked,
and don't batch updates. This applies to *both* courses tracked in this file: the RAG
course's "Progress against the plan" checklist, and the CI/CD course's "COURSE 2"
chapter checklist. If a step is only partially done (explained + skeleton given, but
not yet implemented/verified by the user), say so explicitly rather than marking it
done — the checklist must be resumable cold after a shutdown, with no ambiguity about
what's actually finished vs. just handed off.

## IMPORTANT — standing instruction: per-chapter files for Codex handoff (CI/CD course)

The user works on the actual CI/CD-course implementation with Codex in parallel, in this
same repo. Codex has filesystem access but no visibility into this conversation, so each
chapter's instructions need to exist as a file, not just as chat text. Rule: whenever a
chapter's teaching content is presented to the user in this conversation (explain →
challenge → named file(s) → skeleton → hints), **write that content verbatim — the exact
text posted on screen, not a paraphrase or summary — into its own file at
`chapters/chapter-<N>-<slug>.md`** in the project root that same turn (create `chapters/`
if it doesn't exist yet). If a chapter's guidance is later extended in conversation
(more hints, a correction, a follow-up), update that chapter's file to match rather than
letting it go stale — Codex should always be able to read the current ask straight from
the file.

## IMPORTANT — teaching constraint, read before doing anything

**Do not write the application code for the user.** This is a guided lesson, not a
build-it-for-them task. For each step: explain the concept, explain why it exists,
name the file/class/method to create, give a skeleton (signature + docstring/comment,
not a body), ask the user to implement it themselves, then review what they write and
help debug. Only give a full implementation if explicitly asked. Get the user to predict
data types/shapes before running code, then inspect the real output together. Keep
`main.py` thin — RAG logic lives in `src/rag_demo/`.

See the full constraint list and phase-by-phase teaching sequence in the plan file linked above
(Phases 5–12: Load docs → Chunk → Embeddings → Vector store → Retriever → LCEL chain →
inspect data at every stage → REPL workflow → main.py → verification → batch/stream → production context).

## Environment (done)

- `uv init --name rag-demo --python 3.11` (pinned — system Python is 3.14.x, too new for
  reliable `torch`/`sentence-transformers` wheels at time of writing)
- Dependencies added: `langchain`, `langchain-core`, `langchain-huggingface`, `langchain-openai`,
  `python-dotenv` (and whatever `langchain-text-splitters` transitively pulled in for chunking)
- `.env` (gitignored, real `OPENAI_API_KEY`) + `.env.example` (committed template) both exist
- `.gitignore` covers `.venv`, `.env`, and `models/all-MiniLM-L6-v2` (174MB, not source-controlled)
- `data/` (3 `.txt` files) and `models/all-MiniLM-L6-v2/` copied in from the take-home project

## Progress against the plan

- [x] **Step A — Load documents**: `src/rag_demo/documents.py` — `load_documents(folder_path) -> list[Document]`.
      Implemented, verified: 3 docs, metadata `{"source": filename}` correct, `page_content` lengths checked
      against file byte sizes (discussed UTF-8 char-vs-byte discrepancy).
- [x] **Step B — Chunk documents**: `src/rag_demo/knowledge_base.py` — `KnowledgeBase.__init__` builds
      `self.text_splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=100)`;
      `split_documents()` wraps it. Verified: 415 chunks total.
- [x] **Step C — Embeddings**: `KnowledgeBase.__init__` also builds
      `self.embeddings = HuggingFaceEmbeddings(model_name="models/all-MiniLM-L6-v2")`.
      Verified: `embed_query()` returns a `list[float]` of length 384. Discussed and *decided against*
      `encode_kwargs={"normalize_embeddings": True}` — redundant since `InMemoryVectorStore` uses
      cosine similarity, which is scale-invariant.
- [x] **Step D — Vector store**: `KnowledgeBase.build_index(self, folder_path: str) -> None` implemented —
      calls `load_documents()`, then `self.split_documents()`, then
      `self.vector_store = InMemoryVectorStore.from_documents(documents=chunks, embedding=self.embeddings)`.
      Verified (user's run + independently re-run by assistant): `similarity_search("Who was Ada Lovelace?", k=3)`
      returns 3 `Document`s, all `metadata["source"] == "adalovelace.txt"` — doubles as the Phase 10
      "Ada retrieval test". Module-level test/print code was correctly removed from `knowledge_base.py`
      (it was originally at import scope, which would have re-run on every import — fixed).
      Two small non-blocking cleanups still outstanding, left to the user's discretion: unused
      `from pprint import pprint` import, and the `if not documents: return None` guard in `build_index`
      runs after the load/split work it's meant to guard against (should move earlier, or just be dropped).
- [x] **Step E — Real retriever**: `KnowledgeBase.as_retriever(self, k: int = 5)` implemented, wrapping
      `self.vector_store.as_retriever(search_kwargs={"k": k})`. Verified: `retriever.invoke(...)` output
      matches `similarity_search()` exactly; `retriever.batch([...])` correctly routed 3 different
      questions (Jupiter/CRISPR/Ada) to their respective source documents — all three Phase 10
      per-document retrieval tests effectively passed. Also caught and fixed a real bug along the way:
      `from documents import load_documents` worked when running `knowledge_base.py` directly as a
      script (script's own dir goes on `sys.path`) but broke under package import (`from
      rag_demo.knowledge_base import KnowledgeBase`, as `main.py` will do) — fixed by using the
      absolute import `from rag_demo.documents import load_documents`, confirmed working both ways.
      The two minor Step D cleanups (unused `pprint` import, `if not documents` guard ordering) are
      still outstanding/optional — not revisited.
- [ ] **Phase 6 — LCEL chain (IN PROGRESS)**: building this incrementally, in sub-steps:
      - [x] `src/rag_demo/formatting.py` — `format_docs(docs: list[Document]) -> str` implemented and
            verified (joins `page_content` with `"\n\n"`; tested via `uv run python -m rag_demo.formatting`,
            confirmed the project is a properly installable package — `-m` module execution works cleanly).
      - [x] Prompt template — built and tested standalone (not yet moved into `pipeline.py`, which doesn't
            exist yet). `ChatPromptTemplate.from_template("...")` with `{context}`/`{question}` placeholders
            and "answer only from context, say you don't know otherwise" instructions (mirrors old `rag.py`'s
            system prompt). Verified: `.invoke({...})` → `ChatPromptValue` → `.to_messages()` → a list of
            exactly one `HumanMessage` (noted as a discussion point: `.from_template()` bundles everything —
            instructions + both placeholders — into a single Human message, unlike the old code's separate
            system/human messages; `ChatPromptTemplate.from_messages([("system", ...), ("human", ...)])` is
            the alternative if a system/human split is wanted later — optional, not required, not decided).
      - [x] **RunnableParallel + RunnablePassthrough deep dive**: user built
            `context_chain = retriever | RunnableLambda(format_docs)` and
            `parallel = RunnableParallel(context=context_chain, question=RunnablePassthrough())`, then ran both
            `parallel.invoke("Tell me about Jupiter")` (succeeded: `{"context": <str>, "question": <str>}`, both
            correctly shaped) and `parallel.invoke({"question": "Tell me about Jupiter"})` (user reported it
            errored; assistant reproduced independently to get exact traceback: `AttributeError: 'dict' object
            has no attribute 'replace'`). Explained why: `RunnableParallel` sends the *identical* raw input to
            every branch — with a dict input, the `question` passthrough branch would've echoed back the whole
            nested dict (wrong shape), and the `context` branch's retriever tried to embed the dict directly,
            crashing inside the tokenizer's string-cleaning step (`.replace`) before even reaching `format_docs`.
            Tied this back to why `chains_v1.py`'s `demo_passthrough_chain()` needed an extra unwrapping
            `RunnableLambda` — same root cause, dict-shaped invoke.
            **Design decision made**: this chain only ever takes one question, so the chosen invocation shape
            going forward is a **plain string** (`chain.invoke("some question")`, matching the working
            `result_a` case) — not a dict. `RAGPipeline.ask(question: str)` will call `self.chain.invoke(question)`
            accordingly. (Noted but not used: the `itemgetter("question")`-per-branch pattern is the standard
            fix if dict-shaped multi-input invocation were ever needed later — it isn't, for this project.)
      - [x] **`src/rag_demo/pipeline.py` (`RAGPipeline` class)**: implemented and verified end-to-end.
            `__init__` builds the prompt template, `self.context_chain = retriever | RunnableLambda(format_docs)`,
            and `self.chain = RunnableParallel(context=self.context_chain, question=RunnablePassthrough()) | prompt
            | llm | StrOutputParser()`. `ask(question)` calls `self.chain.invoke(question)`. Ran via
            `uv run python src/rag_demo/pipeline.py` (test script in the `if __name__ == "__main__"` block:
            `load_dotenv()`, build `KnowledgeBase`, `kb.build_index("data")`, `retriever = kb.as_retriever(k=3)`,
            `ChatOpenAI(model="gpt-4o-mini", temperature=0)`, `rag_pipeline.ask("Who was Ada Lovelace?")`) — real
            OpenAI call succeeded, returned a correct, context-grounded answer. Confirmed `type(ai_response)` is
            `langchain_core.messages.base.TextAccessor` (a `str` subclass used for `.text`/`.text()` backward-compat
            in this LangChain version) rather than plain `str` — behaves identically to `str` everywhere, not a bug.
            Also hit and explained a harmless `huggingface/tokenizers` fork-parallelism warning (fix: add
            `TOKENIZERS_PARALLELISM=false` to `.env`) — cosmetic, unrelated to chain correctness.
- [x] **Phase 7 — inspect every stage**: no new code — walked the real assembled `rag_pipeline.chain`
      (a `RunnableSequence`) via its `.steps` list (`[RunnableParallel, ChatPromptTemplate, ChatOpenAI,
      StrOutputParser]`), invoking each stage on a fresh question ("What is Crispr?", deliberately different
      from earlier Ada tests) and confirming predicted types at every hop: `str` → `dict{context,question}` →
      `ChatPromptValue` → `AIMessage` → `TextAccessor(str)`. User independently verified
      `stage3.content == stage4` (`True`) — confirms `StrOutputParser` is just extracting `.content`. Also
      inspected `AIMessage.response_metadata` (token usage, model name, finish_reason) — noted as relevant
      later for Phase 12 (cost/observability), not used yet. Mental model confirmed accurate end-to-end.
- [ ] **Phase 8 — REPL workflow**: effectively already in place (user already runs modules via
      `uv run python -m rag_demo.<module>` and has a working VS Code REPL habit) — mostly a documentation/
      write-up step, not new skills. Not formally written up yet.
- [x] **Phase 9 — main.py**: implemented and verified. Thin orchestration only: `load_dotenv(find_dotenv(usecwd=True))`
      (more robust than bare `load_dotenv()` — resolves `.env` from actual cwd, not an assumed relative path),
      builds `KnowledgeBase`/`build_index("data")`, `as_retriever(k=3)`, `ChatOpenAI(model="gpt-4o-mini",
      temperature=0)`, `RAGPipeline`, then a `while True` input loop with a real exit condition
      (`"bye"`/`"exit"`/`"quit"`) — an improvement over the old `rag.py`'s bare infinite loop. Verified live:
      asked "What is Jupiter?" via the real CLI, got a correct grounded answer, exited cleanly on "quit".
      Two minor cleanup items noted while reviewing (not yet addressed, low priority): `src/rag_demo/__init__.py`
      has a leftover scratch `Document(...)` expression (harmless but runs on every import — should be emptied),
      and `src/rag_demo/test_script.py` is a stale, superseded early draft of `RAGPipeline` (nothing imports it,
      just clutter).
- [x] **Phase 10 — verification exercises**: complete. Ada/Jupiter/CRISPR retrieval tests passed during
      Steps D/E and Phase 7. Out-of-scope test done live via `main.py`: asked "What's the capital of
      France?", got a correct "I don't know." (not a hallucinated answer). Inspected `retriever.invoke(...)`
      for that question in the REPL — confirmed the retriever has no relevance threshold, it always returns
      top-k "closest available" chunks even when none are truly relevant (one chunk was a false-positive
      match on the word "French" in `adalovelace.txt`, nothing to do with the country). Confirms the
      "don't hallucinate" behavior is entirely the LLM following the prompt's instructions, not the
      retriever filtering for relevance.
- [x] **Phase 11 — batch/async/stream awareness**: complete. `rag_pipeline.chain.batch([3 questions])`
      returned a `list` of 3 `TextAccessor` answers, each correctly grounded in its own source document
      (Ada/CRISPR/Jupiter) — same independent-parallel-routing behavior as the Step E retriever `.batch()`
      demo, now confirmed at the top of the fully assembled chain. `.ainvoke()`/`.abatch()`/`.astream()`
      covered conceptually only (async for concurrent requests without blocking; streaming for
      token-by-token output) — not implemented, per the plan.
- [x] **Phase 12 — production engineering context**: complete (discussion only, no code). Covered:
      in-memory vs. persistent vector DB, single-process vs. FastAPI/deployed service, fixed chunking vs.
      evaluated chunking, similarity-only vs. hybrid+reranked retrieval (tied back to the Phase 10
      false-positive "French" match as a concrete example of what reranking would catch), no evaluation
      vs. an automated eval suite (Phase 10's manual spot-check → automated at scale), print debugging vs.
      LangSmith/LangFuse tracing (tied back to `AIMessage.response_metadata` already inspected in Phase 7),
      `.env` vs. managed secret stores, and where Docker fits (reproducible env incl. local MiniLM weights).

## COURSE COMPLETE (2026-08-20)

All 12 phases done. The app is a fully working, real LCEL RAG pipeline — real retriever (replacing
`chains_v1.py`'s `fake_retriever`), real vector store, real OpenAI calls, thin `main.py` CLI, all four
target Runnable concepts (`RunnableSequence`/`RunnableParallel`/`RunnablePassthrough`/`RunnableLambda`)
understood and exercised end-to-end, plus verification tests and a production-context discussion.

**All optional cleanup items also closed out (2026-08-21):**
- Phase 8 write-up done — added a short "Development workflow" section to `README.md` (the `-m` module-run
  pattern + VS Code REPL habit).
- `src/rag_demo/__init__.py` emptied (was a leftover scratch `Document(...)` expression) — confirmed
  package still imports cleanly.
- `src/rag_demo/test_script.py` was already gone (user had cleared it independently).
- `build_index`'s `if not documents: return None` guard moved to right after `load_documents`, before
  `split_documents` — verified via `uv run python -m rag_demo.knowledge_base`, same output as before.
- The "unused `pprint` import" note turned out to be stale — `pprint` is actually used in
  `knowledge_base.py`'s `if __name__ == "__main__":` block. Corrected here as a reminder that this file
  is a summary, not ground truth — always verify against the real code.

**Nothing outstanding.** If a future session resumes this project, there's no required next step —
check in with the user about what they want to do next (extend the project further, or something new).

## COURSE 2 — CI/CD (started 2026-08-25, IN PROGRESS)

A second guided course, independent of the RAG course above (that one is finished — nothing
here supersedes it). Goal: evolve this project into a small production-style app to teach CI/CD
fundamentals (change → test → review → merge → auto-deploy) using GitHub Actions + Google Cloud
Run, with FastAPI/testing/Docker/linting as supporting concepts, not their own deep-dive.
**Same teach-by-doing constraint as the RAG course**: explain → small challenge → name the
file(s) → rough description → hints → user writes the code → inspect the real result → verify →
fix-it-yourself challenges if wrong. Terminal commands are given explicitly with a one-line
explanation. No Kubernetes.

**Full plan** (8 chapters, repo-inspection findings, rationale for every design choice):
`/Users/sinclairmacbook/.claude/plans/iridescent-hatching-squirrel.md`

User context for this course: GCP account exists but no project yet (Chapter 5 includes
project/billing/API setup); public GitHub repo is fine (simplifies Chapter 8 branch
protection); Chapter 6 CD auth deliberately uses Workload Identity Federation, not a
downloaded service-account key (user's explicit steer, values avoiding the long-lived-
credential habit over saving setup time).

Each chapter's teaching content is also written verbatim to its own file in `chapters/`
(e.g. `chapters/chapter-01-fastapi.md`) so Codex — which the user runs against this same
repo in parallel for the actual implementation work — can read the exact ask without
needing this conversation. Keep those files in sync if a chapter's guidance changes.

### Progress against the CI/CD plan

- [x] **Chapter 1 — FastAPI**: `src/rag_demo/api.py` implemented and verified. Reuses
      `KnowledgeBase`/`RAGPipeline` unchanged, built once at import time. All 5 endpoints
      live-tested with a running `uvicorn` server (not just read): `/health` → `{"status":"ok"}`;
      `POST /query` → real OpenAI call, correct grounded Ada Lovelace answer; `GET /documents`
      → real file listing; `POST /documents` upload/`DELETE /documents/{filename}` round-tripped
      successfully and correctly rebuild the index (`rebuild_rag_pipeline()`) each time; non-`.txt`
      upload rejected (400); delete of nonexistent file rejected (404); path-traversal delete
      attempts safely blocked (Starlette route matching + explicit `filename in (".", "..", "...")`
      guard). Design decision: `main.py`'s CLI loop left untouched, kept alongside the new API as
      a second way to exercise the pipeline. Two cosmetic comment typos noted, not fixed (user's
      call, non-blocking): "stame steps" (api.py:16), "POST /docuemnts" (api.py:73).
- [x] **Chapter 2 — Testing**: `tests/` created, `pytest` added as a dev dependency
      (`pyproject.toml` `[dependency-groups] dev`). Implemented and verified — assistant ran
      `uv run pytest -v`, all 4 tests pass (26.42s, dominated by the real-embedding integration
      test). `tests/test_formatting.py` — unit test, hand-built `Document`s, exact-string assert.
      `tests/test_documents.py` — unit test against the real `data/` folder (now 4 files after
      `lang_chain.txt` was added alongside the original 3; asserts `len(documents) == 4` and
      `"adalovelace.txt"` in sources). `tests/test_knowledge_base.py` — integration test, real
      `KnowledgeBase.build_index("data")` + real embedding model, asserts Ada Lovelace question
      retrieves from `adalovelace.txt`. `tests/test_pipeline.py` — item 4 ("your call") was
      answered by writing a stub-LLM test rather than skipping: `RunnableLambda` stubs stand in
      for both the retriever and the LLM (no real OpenAI call), captures the assembled prompt via
      `.to_string()` and asserts it contains both the injected context and the question, and
      asserts the final output equals the stub's canned response — exercises `RAGPipeline`'s own
      wiring in isolation. Confirms `RAGPipeline.__init__(retriever, llm)` already supported
      dependency injection with no changes needed. Two harmless comment typos noted, not fixed
      (user's call, same as the Chapter 1 precedent): `test_pipeline.py:19` "RAGPipleline",
      `test_documents.py:13` "ta know data file".
- [x] **Chapter 3 — Git/GitHub**: complete, verified via `gh`/`git` state (not just user report).
      Decision: `.DS_Store` (all 3 instances) and `ignore.md` both added to `.gitignore` and left
      on disk, not committed (user's call). Initial commit `df36fc8` ("Initial commit: RAG
      pipeline, FastAPI, tests"). Public repo created at
      `https://github.com/mr-j-sinclair/rag-demo` via `gh repo create --source=. --remote=origin`,
      pushed with `git push -u origin main`. Feature-branch practice run: branch
      `readme-change-fastapi` → README tweak → commit → push → `gh pr create --fill` (assistant ran
      this one directly, at the user's explicit instruction) → PR #1 → `gh pr merge --squash` →
      merged commit `1d0a33a` on `main`, confirmed via `gh pr view 1` (`state: MERGED`). Local repo
      back on `main`, up to date with `origin/main`, clean working tree. Minor non-blocking loose
      end: local `readme-change-fastapi` branch still exists locally post-merge (`git branch -d
      readme-change-fastapi` to clean up, whenever).
- [x] **Chapter 4 — Basic CI**: `.github/workflows/ci.yml` implemented and verified — assistant
      confirmed via `gh run list` (latest run on `main`, triggered by the merge: `success`, 1m8s)
      and read the actual workflow file. Triggers on `push`/`pull_request` to `main`.
      Steps: `actions/checkout@v4` → `astral-sh/setup-uv@v6` → `uv sync --locked` →
      `actions/cache@v4` restore/save for the embedding model → download from HF Hub
      (`sentence-transformers/all-MiniLM-L6-v2`) only on cache miss → `ruff check .` →
      `uv run pytest`. `ruff` added as a dev dependency (`pyproject.toml`). Real (unplanned)
      failure-then-fix arc replaced the plan's artificial "break a test" exercise: first CI run
      failed for real (`e2f6569`) because `models/all-MiniLM-L6-v2` is gitignored — a fresh
      runner has no local copy, so `HuggingFaceEmbeddings` had nothing to load. Fixed by
      downloading the model from the HF Hub in CI (`a5a7e98`), then added the cache step so it's
      not re-downloaded every run (`a3fff0e`). Merged via PR #2 (`ci_setup` branch → `main`,
      commit `ccfee60`). Notable: this is the same root-cause/fix-direction (local gitignored
      model → HF Hub id) that Chapter 5 was already going to raise for the Docker build — should
      make that chapter faster since the pattern's now familiar.
- [x] **Chapter 5 — Docker + Cloud Run** (COMPLETE 2026-08-27): **Build approach changed 2026-08-27,
      before starting**: image is built remotely via Cloud Build (`cloudbuild.yaml` +
      `gcloud builds submit`), not locally — no Docker Desktop on this laptop at all (low-power
      Intel Air; assistant pushed back that this machine's x86_64, so it wouldn't hit the usual
      Apple-Silicon emulation tax, but the user's reasoning still held and Cloud Build was
      chosen). Full rationale/pros-cons in the plan file and `chapters/chapter-05-docker-cloudrun.md`.
      - [x] **Step 1 — GCP project setup**: done, verified independently via `gcloud projects
            describe`/`gcloud billing projects describe`/`gcloud services list --enabled`.
            Project `langchain-rag-example` (user deliberately chose this over the suggested
            `rag-demo-cicd` — public-facing, intended to scale beyond a course exercise, "demo"
            was the wrong name). Billing linked, Cloud Run + Artifact Registry + Cloud Build APIs
            enabled.
      - [x] **Step 2 — `Dockerfile` + `.dockerignore` + the two deliberate challenges**: done,
            reviewed in detail (not just skimmed). Correct uv Docker layer-caching pattern;
            embedding model pre-downloaded at build time. Challenge (a): `KnowledgeBase`'s
            `model_path` switched from the local gitignored folder to the HF Hub id
            `sentence-transformers/all-MiniLM-L6-v2`. Challenge (b): CPU-only torch via
            `pyproject.toml` `[tool.uv.sources]`/`[[tool.uv.index]]`, scoped to Linux only —
            verified for real via `uv lock --check` (lockfile resolves `torch==2.2.2+cpu` on
            Linux/x86_64, unaffected on macOS). Found and helped fix a real regression: the
            Hub-id switch broke Chapter 4's CI caching (`ci.yml` was still targeting
            `models/all-MiniLM-L6-v2`, a path nothing reads anymore) — fixed in two verified
            passes against real Actions runs, final state confirmed via run `33091840010`:
            `Cache hit for: embedding-model-all-MiniLM-L6-v2-v2`, download step correctly
            skipped, all tests + lint pass. See the chapter file for full detail.
      - [x] **Step 3 — `cloudbuild.yaml`**: done, verified via `gcloud builds list` (build
            `78d1f731...`, `SUCCESS`, 3m31s) and `gcloud artifacts docker images list`
            (`.../rag-demo/api:latest` confirmed present, ~1.2GB). Repo `rag-demo` created in
            `europe-west2` (region chosen over `us-central1` — UK-based user/audience).
      - [x] **Step 4 — manual `gcloud run deploy` + verification**: done. Real debugging
            moment along the way: revision `00002` (512Mi/1 CPU) failed with a container
            startup health-check timeout while the *identical* config on revision `00001` had
            succeeded — consistent with running right at a resource ceiling. Bumped to 1Gi
            (revision `00003`), which fixed it reliably. Verified independently (not just
            from user-pasted terminal output): live URL
            `https://rag-demo-api-j5o6qpnbta-nw.a.run.app`, `Ready` condition `True`,
            `GET /health` → `{"status":"ok"}`, `POST /query` returns a real, correct,
            context-grounded Ada Lovelace answer from the actual deployed service.
      **Chapter 5 complete.** GCP project live, image builds via Cloud Build only (no local
      Docker used at any point), image in Artifact Registry, FastAPI app running on a real
      public HTTPS Cloud Run URL.
- [x] **Chapter 6 — Basic CD (COMPLETE 2026-08-28)**: all 3 steps implemented and
      independently verified, not just taken on the user's report. Step 1 (WIF pool +
      provider + `github-deployer` service account + 4 IAM roles + federation binding):
      verified via `gcloud iam workload-identity-pools describe`/`providers describe`/
      `service-accounts describe`/`projects get-iam-policy`/`service-accounts
      get-iam-policy` — pool and provider `ACTIVE`, attribute condition correctly scoped
      to `mr-j-sinclair/rag-demo`, all 4 roles present (`run.admin`,
      `artifactregistry.writer`, `cloudbuild.builds.editor`, `iam.serviceAccountUser`),
      `roles/iam.workloadIdentityUser` binding scoped to the exact repo principalSet.
      Step 2 (`gh secret`/`gh variable`): verified via `gh secret list`/`gh variable
      list` — exactly `OPENAI_API_KEY` (secret) + `GCP_SERVICE_ACCOUNT` +
      `GCP_WORKLOAD_IDENTITY_PROVIDER` (variables), nothing extra. Step 3
      (`.github/workflows/cd.yml`): read the real file — correct WIF auth via
      `google-github-actions/auth@v2` referencing `vars.*`, Cloud Build triggered via
      `gcloud builds submit --config cloudbuild.yaml`, `gcloud run deploy` with
      `OPENAI_API_KEY` sourced from `secrets.OPENAI_API_KEY` (no hardcoded key anywhere,
      confirmed no JSON key files exist in the repo). Merged via PR #3 (`53ebb7a`) +
      fixup `9053fa7` (suppressed Cloud Build log streaming). **Verification**: real
      Actions run `33192544565` confirmed `success` (`deploy` job, 5m2s) via `gh run
      view`; `gcloud run revisions list` shows active revision `rag-demo-api-00004-h6s`
      deployed at `2026-08-28 17:21:46 UTC` **by `github-deployer@...iam.gserviceaccount.com`**
      (not the user's own account — proof this was a genuine automated WIF deploy, not a
      manual one); live `/health` → `{"status":"ok"}` and live `/query` (Ada Lovelace)
      both hit fresh and correct. **Chapter 6 complete — no further stages within it.**
- [x] **Chapter 7 — Real feature via the workflow (COMPLETE 2026-09-12)**: dense/sparse/hybrid
      retrieval, built entirely through branch → PR → CI → merge → CD (no direct pushes to
      `main`). `chapters/chapter-07-hybrid-retrieval.md` written 2026-09-03, **design revised
      same day before implementation started** — user asked (working with Codex in parallel)
      for explicit flags for all three strategies, not hybrid-only as originally taught. Scope
      question resolved via `AskUserQuestion`: flag lives on `KnowledgeBase` only
      (`main.py`/`api.py` unchanged) — CLI/API-level exposure considered and deliberately
      deferred to keep this chapter's surface matched to the branch→PR→CI→CD process being
      taught. New deps identified and verified to resolve cleanly against the pinned
      `langchain==1.3.15`: `langchain-classic` (`EnsembleRetriever`), `langchain-community`
      (`BM25Retriever`), `rank-bm25` (BM25 scoring itself) — the original course plan only
      anticipated `rank_bm25`; the other two are needed because this project uses LangChain's
      newer modular v1 package split.
      **Implemented and independently verified 2026-09-12** via branch `hybrid-retrieval` → PR
      #6 → CI → squash-merge → CD, matching the taught process exactly:
      - Code (`src/rag_demo/knowledge_base.py`, read in full): `build_index` now stores
        `self.chunks` on the instance (previously a local var discarded after building the
        vector store); `as_retriever(k, mode="hybrid")` validates `mode` against
        `{"dense", "sparse", "hybrid"}` (raises `ValueError` with a clear message otherwise),
        builds only the retriever(s) the requested mode needs, and returns an
        `EnsembleRetriever(retrievers=[dense, sparse], weights=[0.5, 0.5])` for `"hybrid"`.
        Same return-type contract regardless of mode — `RAGPipeline`/`api.py`/`main.py`
        needed zero changes, as designed.
      - Tests (`tests/test_knowledge_base.py`, read in full): one real integration test per
        mode (dense → Ada Lovelace query, sparse → BM25 exact-phrase "Bernoulli numbers" query,
        hybrid → "Great Red Spot" → Jupiter doc) plus `test_retriever_rejects_invalid_mode`
        (`pytest.raises(ValueError, match=...)`). Ran the full suite locally
        (`uv run pytest -v`): all 7 tests pass (the 3 pre-existing plus these 4), 71.7s. One
        harmless `DeprecationWarning` noted (`langchain_community.retrievers.BM25Retriever` —
        `langchain-community` is being sunset in favor of standalone integration packages);
        cosmetic, not a correctness issue, not acted on.
      - Process: PR #6 (`hybrid-retrieval` → `main`), merged `76dd60d` — confirmed via
        `gh pr view 6` (`state: MERGED`). CI run `34704316081` on the feature branch: `success`.
        CD run `34704662608` on `main` post-merge: `success` — confirmed via `gh run view`,
        not just the user's report.
      - Deployment: confirmed via `gcloud run revisions describe` that revision
        `rag-demo-api-00006-7hz` is `Ready: True` and carries 100% of traffic (`gcloud run
        services describe`), and hit the live URL directly — `GET /health` →
        `{"status":"ok"}`.
      **Chapter 7 complete.**
- [x] **Chapter 8 — Quality/review/docs (COMPLETE 2026-09-30, one optional demo
      outstanding — see "Final verification" at the end of this entry)**: real `ruff`
      config, branch protection + required reviewers, optional Makefile, full README rewrite.
      (History of the Step 1 review cycle below, kept for the record.)
      `chapters/chapter-08-quality-review-docs.md` written 2026-09-12 — final chapter of
      the CI/CD course. **Diverged from the original taught skeleton starting
      2026-09-21**: PR #7 ("Configure Ruff code quality checks") opened for Step 1, and
      **Vitali (`VitaliLupusor` — confirmed real via his actual GitHub review, no longer
      the tentative note from 2026-09-16) requested changes**: no formatter check, too
      narrow a linter rule set, no static type checker at all. Addressed all three,
      independently verified (not just user report):
      - Formatter (`ruff format`) applied repo-wide (9 files, purely cosmetic — confirmed
        via `ruff check .`/`pytest` unaffected) + a `Format check` CI step.
      - Linter broadened from 5 to ~28 rule categories (Vitali's suggested list, minus
        `T20`/`ANN` — deliberately deferred, see below — and `DOC`, which does nothing
        without ruff's preview mode). Real findings fixed in code (not suppressed):
        unnecessary pre-return assignments, dead commented-out code, a manual loop → list
        comprehension, a `global` statement, a long inline exception message, whitespace
        inside string literals. `tests/*` per-file-ignores extended to `S101`, `PLR2004`,
        `ARG001` — all three are real false positives specific to how tests are written.
      - `mypy` added (new dev dependency) with a minimal config
        (`exclude = ["^models/"]` — mypy, unlike ruff, doesn't auto-skip
        `.gitignore`'d paths, so it was type-checking the vendored embedding model's own
        training script until excluded). One real finding fixed via
        `typing.cast(RunnableSequence, rag_pipeline.chain).steps` in `pipeline.py`
        (LangChain's `|` operator returns a broader type than what's actually built at
        runtime). CI gained a `Type check` step. `uv run mypy .` passes clean.
      - **Explicit decision with the user**: merge this scope now rather than also
        annotating the whole codebase for `ANN` in the same PR (smaller, more reviewable
        diff). Follow-up steps for if Vitali re-rejects over missing annotations are
        written into `chapters/chapter-08-quality-review-docs.md`'s "Codex follow-up"
        section — not started, only to be picked up if actually requested in review.
      - Verified before pushing: `uv run ruff check .`, `uv run ruff format --check .`,
        `uv run mypy .`, `uv run pytest` (7 tests) all pass.
      **Open item, still not resolved**: Barry's GitHub username still isn't known —
      needed before Step 2 (required reviewers/`CODEOWNERS`); don't guess it. Steps 2-4
      (branch protection, optional Makefile, README rewrite) not started.
      **Final verification (2026-09-30, independently checked, not user report)**:
      - PR #7: Vitali `CHANGES_REQUESTED` (09-19) → approved (09-25, both his accounts
        `VitaliLupusor` + `vitali-lupusor-cognizant`) → merged `d4d4a0a` (09-26). His 4
        inline comments were all resolved across PR #7 + PR #9: broader lint list (#7),
        `mypy` → `ty` (#9), `fastapi.status.HTTP_4xx` constants instead of literals (#9),
        "Persistent user preferences" section removed from `AGENTS.md` (#9). So the initial
        rejection is closed out, not an open item. `ANN` was never re-requested — the
        "Codex follow-up" in the chapter file was correctly never started.
      - PR #8 (README contribution/CI/CD docs) merged `7d4ca91`; PR #9 ("Update CI
        documentation, migrate to ty, and clarify HTTP status codes") approved by Vitali
        (both accounts, 09-28), merged `ff7212b` (09-30). Post-merge CI `36684852896` and
        CD `36684852996` both `success`.
      - Deploy: revision `rag-demo-api-00009-7f4` serving 100%, created by
        `github-deployer@...` (automated WIF deploy); live `/health` OK and `/query` (Ada
        Lovelace) returns a correct grounded answer.
      - Local: `ruff check .`, `ruff format --check .`, `ty check` all pass.
      - Branch protection on `main` (via `gh api .../branches/main/protection`): required
        status check `test` (strict/up-to-date), 1 approving review, stale approvals
        dismissed, `enforce_admins: true` (applies to the repo owner too), force-push and
        deletion disabled.
      - Deviations from the taught skeleton, both deliberate and documented in README:
        no `CODEOWNERS` (`require_code_owner_reviews: false`; reviews requested manually;
        Barry never became a reviewer — Vitali was the only real reviewer), and no
        Makefile ("This project does not use a Makefile").
      - `update-documentation` branch deleted locally + remotely. Stale leftovers, harmless:
        local `create_cd`/`fix-cd-log-streaming`, remote `chore/sync-course-metadata`,
        `ci_setup`, `create_cd`, `fix-cd-log-streaming`, `readme-change-fastapi`.
      - **Only outstanding item (optional demo, config already proven via API)**: the
        chapter's "direct push to `main` is rejected" demonstration hasn't been run live.
        Commands are in the chapter file's "Completion" section.

## Key design decisions already made (don't re-litigate without reason)

- `KnowledgeBase` (class) owns index-building state: splitter, embeddings, vector store.
- `RAGPipeline` (class, not yet built) will own the query-time chain — composition
  (`RAGPipeline` *has-a* retriever and *has-a* LLM), not inheritance.
- `load_documents` and (soon) `format_docs` are plain functions, not methods — stateless transforms.
- No custom `Retriever` class — LangChain's `vector_store.as_retriever()` already provides that abstraction.
- `main.py` stays thin orchestration only.

## Session log

- **2026-08-17**: Environment set up (`uv init`, dependencies, `.env`/`.env.example`/`.gitignore`,
  data + model copied in). Steps A, B, C implemented and verified. Took a break; this `CLAUDE.md` created.
- **2026-08-18**: Step D implemented, reviewed, and verified (incl. fixing a module-level
  import-side-effect issue). Step E explained and skeleton given; awaiting user implementation.
- **2026-08-19**: Step E implemented, reviewed, and verified — found/fixed a script-vs-package-import
  bug along the way (`from documents import ...` → `from rag_demo.documents import ...`). All of
  Steps A–E (the full "build a real retriever" arc) now complete. Moved into Phase 6: `format_docs`
  done, prompt template built and tested standalone. RunnableParallel/RunnablePassthrough exercise
  completed — user ran both invoke shapes, assistant reproduced the dict-input error to get the exact
  traceback (`AttributeError: 'dict' object has no attribute 'replace'`) and explained root cause;
  design decision locked in: chain takes a plain string question, not a dict. Handed off `pipeline.py`/
  `RAGPipeline` (skeleton given, not yet implemented).
- **2026-08-20**: `RAGPipeline` implemented by the user and verified — full end-to-end run against real
  OpenAI API succeeded (`ask("Who was Ada Lovelace?")` returned a correct, context-grounded answer).
  Explained a harmless `huggingface/tokenizers` fork-parallelism warning (fix: `TOKENIZERS_PARALLELISM=false`
  in `.env`) and why `type(ai_response)` is `TextAccessor` not `str` (a `str` subclass, behaves identically).
  Phase 6 (LCEL chain) is now fully complete. Later same day: Phase 7 done — walked
  `rag_pipeline.chain.steps` stage-by-stage on a fresh question, all predicted types confirmed, user
  self-verified `StrOutputParser` just extracts `.content`. Later same day: Phase 9 done —
  `main.py` implemented (thin orchestration + input loop with real exit condition), verified live via
  the actual CLI ("What is Jupiter?" → correct grounded answer → clean exit on "quit"). Later same day:
  Phase 10 done — out-of-scope question ("capital of France?") correctly got "I don't know.", and
  inspecting the retriever's actual top-3 chunks in the REPL confirmed retrievers have no relevance
  threshold (a false-positive "French"/"France" keyword match came back). Later same day: Phase 11 done —
  `.batch()` on the full assembled `rag_pipeline.chain` correctly routed 3 independent questions to 3
  correctly-grounded answers. Later same day: Phase 12 discussion delivered (production-context mapping,
  no code) — **all 12 phases now complete. Course finished.** Only optional items remain (see
  "COURSE COMPLETE" section above) — no required next step for a future session.
- **2026-08-25**: RAG course fully wrapped; started **COURSE 2 (CI/CD)**. Inspected the repo fresh
  (confirmed zero git commits, no remote, no tests/lint/Dockerfile/`.github/` yet, `torch` pinned
  without a CPU-only constraint, `models/all-MiniLM-L6-v2` gitignored and loaded by local path —
  flagged as a Chapter 5 concern). Asked the user about GCP readiness (account exists, no project
  yet) and GitHub repo visibility (public is fine); both folded into the plan. User steered Chapter 6
  away from a service-account-key GitHub secret toward Workload Identity Federation for GCP auth —
  plan updated accordingly before approval. Full 8-chapter plan approved and saved to
  `/Users/sinclairmacbook/.claude/plans/iridescent-hatching-squirrel.md`. Added two new standing
  instructions to this file at the user's request: (1) keep the CI/CD chapter checklist below
  updated immediately per chapter, same as the RAG course always did; (2) write each chapter's
  content verbatim into its own file under `chapters/` so Codex (which the user runs against
  this repo in parallel) can see the exact ask without this conversation. Chapter 1 (FastAPI)
  then taught and completed same day: `chapters/chapter-01-fastapi.md` written, user implemented
  `src/rag_demo/api.py` (likely with Codex), assistant independently ran a live `uvicorn` server
  and verified all 5 endpoints for real (see Chapter 1 checklist entry for detail) rather than
  just reading the code. Chapter 1 done.
- **2026-08-26**: Chapter 2 (testing) implemented (likely with Codex) and verified — assistant
  read all 4 test files and ran `uv run pytest -v` independently, all pass. See Chapter 2
  checklist entry for detail, incl. the stub-LLM design decision for `test_pipeline.py`. Chapter 2
  done.
- **2026-08-27**: Chapter 3 (Git/GitHub) taught and completed same day — repo went from zero
  commits to: initial commit, public GitHub repo (`mr-j-sinclair/rag-demo`), and a full
  feature-branch → PR → squash-merge cycle practiced for real (PR #1). `.DS_Store`/`ignore.md`
  gitignored per user's decision (left on disk, not committed). Verified via actual `git`/`gh`
  state, not user report. See Chapter 3 checklist entry for full detail. Chapter 3 done. Later
  same day, user asked to stop tracking `chapters/` in Git (already pushed since the initial
  commit) since it's internal Codex-handoff content, not project docs — decided to untrack going
  forward rather than purge from history (user's call, no force-push needed); gitignored, files
  kept on local disk, committed as `b3cfd9e` and pushed. Then Chapter 4 (Basic CI) taught and
  completed same day — see Chapter 4 checklist entry for the real failure-then-fix arc (gitignored
  embedding model broke the first CI run for real; fixed by downloading from HF Hub + caching).
  Verified via `gh run list` showing a real green run on `main`. Chapter 4 done. Before
  starting Chapter 5, user asked whether the plan had the Docker image built locally or
  remotely, citing the laptop's weak hardware (Intel i7 @ 1.2GHz, 16GB). Assistant pushed
  back with one correction (the machine is x86_64 so it wouldn't hit the Apple-Silicon
  emulation tax that usually explains "Docker is slow on my Mac") but agreed the user's
  underlying goal was sound, especially since Ch6's automated build was already headed
  server-side regardless. User decided: full Cloud Build (`cloudbuild.yaml`), no local
  Docker at all, and Ch6's CD build should match (Cloud Build via `gcloud builds submit`
  instead of the Actions runner running `docker build` itself) for one consistent build
  mechanism. Plan file (`/Users/sinclairmacbook/.claude/plans/iridescent-hatching-squirrel.md`)
  updated accordingly for both chapters, including the WIF service account roles (added
  Cloud Build Editor). Chapter 5 not yet started — will begin with GCP
  project/billing/API setup (now including the Cloud Build API) per the updated plan.
  Later same day, user also asked for `chapters/chapter-06-basic-cd.md` to be created ahead
  of that chapter's actual teaching, containing just a design-decision record (options +
  pros/cons for Ch6's build path) — done. Then Chapter 5 taught and completed end-to-end,
  same day, in 4 verified steps: (1) GCP project setup — project `langchain-rag-example`
  (deliberately renamed from the suggested `rag-demo-cicd` by the user — public-facing,
  meant to scale beyond a course exercise), billing linked, APIs enabled; (2) `Dockerfile` +
  `.dockerignore` + both deliberate challenges (HF Hub embeddings id, CPU-only torch via
  `pyproject.toml`) — found and fixed a real regression this introduced in Chapter 4's CI
  caching, verified via real Actions runs; (3) Artifact Registry repo (`rag-demo`,
  `europe-west2` — chosen over `us-central1` for a UK-based user/audience) + `cloudbuild.yaml`
  — real Cloud Build run verified `SUCCESS`, image confirmed present in the registry;
  (4) manual `gcloud run deploy` — hit and fixed a real resource-sizing issue (a revision
  failed a container-startup health check at 512Mi/1 CPU, an identical prior revision had
  succeeded at the same config; bumping to 1Gi fixed it reliably), then verified the live
  Cloud Run URL directly (not just from user-pasted output): `/health` OK, `/query` returns a
  correct, context-grounded answer. **Chapter 5 complete.** Full detail for every step in
  `chapters/chapter-05-docker-cloudrun.md`. Chapter 6 (Basic CD) not yet started.
- **2026-08-28**: Chapter 6 (Basic CD) taught — full content written to
  `chapters/chapter-06-basic-cd.md` (session continued in the VS Code extension rather
  than the terminal app; same tool, same memory/instruction files, no functional
  difference). Covers: CI-vs-CD distinction, the WIF trust-flow diagram, all 6 `gcloud`
  commands to create the Workload Identity Pool/Provider + `github-deployer` service
  account + its 4 IAM role bindings + the pool-to-service-account federation binding,
  `gh secret`/`gh variable` commands for `OPENAI_API_KEY` + the two WIF identifiers, and a
  `.github/workflows/cd.yml` skeleton (TODOs left for the user, matching Chapter 4's
  `ci.yml` skeleton style) triggered only on push to `main`. Nothing implemented or run
  yet — awaiting the user to work through Step 1 (WIF setup) and report back. Step 1
  completed and independently verified same day (see checklist entry) — all 6 `gcloud`
  resources confirmed via direct `gcloud` inspection, not just user report. Then, later
  the same day, Steps 2 and 3 were completed and reported by the user in one message
  (secrets/variables set, `cd.yml` written, PR merged, a real CD run succeeded, live
  endpoints verified). Independently re-verified all of it rather than trusting the
  paste: read the actual `cd.yml`, confirmed `gh secret list`/`gh variable list`,
  confirmed the real Actions run via `gh run view`, and — the strongest evidence —
  confirmed via `gcloud run revisions list` that the live revision was deployed *by the
  `github-deployer` service account*, not the user's own account, proving the automated
  WIF path actually fired rather than a coincidental manual deploy. **Chapter 6 complete.**
  Chapters 7 (hybrid retrieval feature) and 8 (quality/review/docs) remain in the course;
  neither has been taught yet.
- **2026-09-03**: Chapter 7 (hybrid retrieval) taught — full content written to
  `chapters/chapter-07-hybrid-retrieval.md`. Investigated the real package layout before
  writing anything down: confirmed `EnsembleRetriever`/`BM25Retriever` aren't reachable
  through `langchain`/`langchain_community` as originally planned in this project's
  pinned `langchain==1.3.15` — verified via a dry-run install
  (`uv pip install --dry-run langchain-classic langchain-community rank-bm25`) that all
  three resolve cleanly against the existing lockfile before committing to them in the
  chapter file. Design: `KnowledgeBase.build_index` needs to retain `self.chunks` (a
  small but real change to code the RAG course already finished) so `as_retriever` can
  build a `BM25Retriever` from the same chunks the vector store was built from, then wrap
  both retrievers in an `EnsembleRetriever` — return type/interface unchanged, so nothing
  downstream (`RAGPipeline`, `api.py`, `main.py`) needs touching. This chapter is
  explicitly process-graded (branch → PR → CI → review → merge → watch CD), not just
  code-graded, per the original course plan. Nothing implemented yet — awaiting the user.
  Later same day: user (coordinating with Codex on implementation) asked to change the
  design from hybrid-only to explicit dense/sparse/hybrid flags. Asked a scoping
  question via `AskUserQuestion` (flag on `KnowledgeBase` only vs. also `main.py` CLI
  vs. also `api.py` /query param vs. all three) — user chose `KnowledgeBase`-only.
  Updated `chapters/chapter-07-hybrid-retrieval.md` accordingly: `as_retriever(k,
  mode="hybrid")` now validates `mode` and only builds the retriever(s) the requested
  mode needs; tests extended to one-per-mode plus an invalid-mode `ValueError` case.
  Still nothing implemented — this was a chapter-file/spec revision only.
- **2026-09-12**: Chapter 7 implemented (with Codex) and merged — branch `hybrid-retrieval` →
  PR #6 → CI → squash-merge (`76dd60d`) → CD, following the taught branch→PR→CI→CD process
  exactly. Independently verified rather than taken on report: read `knowledge_base.py` in
  full (matches the revised design — `self.chunks` retained, `as_retriever(k, mode=...)`
  validates and builds only what's needed, `EnsembleRetriever` 0.5/0.5 for hybrid) and
  `tests/test_knowledge_base.py` in full (one integration test per mode + invalid-mode
  `ValueError` case); ran `uv run pytest -v` locally, all 7 tests pass; confirmed via
  `gh pr view 6`/`gh run view` that PR #6 is merged and both the CI run (feature branch) and
  CD run (main, post-merge) succeeded; confirmed via `gcloud run revisions describe`/
  `services describe` that revision `rag-demo-api-00006-7hz` is `Ready` and serving 100%
  traffic, and hit the live `/health` endpoint directly. **Chapter 7 complete.** Only
  Chapter 8 (quality/review/docs) remains in the CI/CD course; not started. Later the same
  day, user asked to write the Chapter 8 file ahead of actually starting it (won't be
  worked on yet). Checked real repo state first rather than writing from the course plan
  alone: `ruff` already a dev dep with CI already running `ruff check .` on bare defaults
  (no `[tool.ruff]` config); confirmed via `gh api .../branches/main/protection` → `404`
  that no branch protection exists; read the current `README.md` (covers setup/run/test/
  endpoints/CLI, missing branch workflow/CI/CD/post-merge sections). Wrote
  `chapters/chapter-08-quality-review-docs.md` — real `ruff` rule-category config,
  branch protection + `CODEOWNERS` via `gh api`, optional Makefile, README extension —
  flagging one real open item rather than guessing: Barry's and Vitali's GitHub usernames
  are still unknown, needed before Step 2 can actually be finished. This is the final
  chapter of the CI/CD course. Nothing implemented — file-only, per the user's request.
- **2026-09-21/22**: Real Chapter 8 Step 1 work, triggered by an actual PR review rather
  than the original taught skeleton. PR #7 ("Configure Ruff code quality checks") had
  been opened (with Codex, in parallel) against the smaller original Step 1 plan; **Vitali
  (`VitaliLupusor`) left a real "Changes requested" review** — confirmed via `gh api
  repos/mr-j-sinclair/rag-demo/pulls/7/reviews`, not assumed — citing no formatter check,
  too narrow a linter, and no type checker at all. Walked the user through all three,
  beginner-paced, one concept at a time: (1) **formatter** — explained `ruff format` vs.
  `ruff format --check` and why CI must use the check-only form (a CI runner's rewrites
  are thrown away with the runner); user ran `ruff format .` (9 files reformatted) and
  added a `Format check` CI step. (2) **linter** — ran Vitali's full ~30-category
  suggestion as a one-off diagnostic (not saved) to measure real impact before deciding:
  found `T20`/`print()` (44 hits — false positives, this is an intentional-debug-output
  CLI app) and `ANN`/annotations (22 hits — deliberately deferred to pair with mypy) were
  the dominant, mostly-noise buckets; recommended adopting everything else now. User
  implemented the resulting `select` list plus a `tests/*` per-file-ignore for
  `S101`/`PLR2004`/`ARG001` (real false positives specific to test code), then fixed the
  ~14 real remaining findings (unnecessary pre-return assignments, dead commented code, a
  loop→comprehension rewrite, a `global` statement judgment call, a long inline exception
  message, whitespace inside string literals the formatter can't reach) — including
  catching two real learning moments along the way: a misplaced `# noqa: TRY003` that
  silently did nothing (noqa suppresses only the line mypy/ruff *reports*, not wherever
  it's visually placed on a multi-line statement) and a `&&`-chained shell command that
  silently skipped `ruff format .` because `ruff check --fix` had already exited non-zero.
  (3) **mypy** — explained static typing vs. Python's runtime dynamic typing from
  scratch; user added it as a dev dependency with a minimal config. First real run
  surfaced 10 of 11 errors from `models/all-MiniLM-L6-v2/train_script.py` — the vendored,
  gitignored embedding model, not the user's code — which led to a genuinely useful
  discovery: `ruff check .` silently respects `.gitignore` by default, mypy does not;
  fixed via `exclude = ["^models/"]`. The one real remaining finding
  (`pipeline.py`'s Phase-7 `rag_pipeline.chain.steps` inspection code) was fixed with
  `typing.cast(RunnableSequence, rag_pipeline.chain).steps`, explained as "changes what
  mypy believes, never what runs" — user explicitly chose this over a blanket `# type:
  ignore`, reasoning that Vitali would be reviewing it again. Explicit scope decision made
  with the user: merge now with `ANN` still deferred, rather than also annotating the
  whole codebase in this PR; follow-up steps written into
  `chapters/chapter-08-quality-review-docs.md`'s new "Codex follow-up" section, gated on
  Vitali actually re-requesting it in the next review round (not to be started
  preemptively). Verified before pushing: `ruff check .`, `ruff format --check .`,
  `mypy .`, `pytest` (7 tests) all pass. `CLAUDE.md` and
  `chapters/chapter-08-quality-review-docs.md` both updated same-session per this file's
  own standing instructions (not deferred). Committed and pushed to `quality-review-docs`
  (PR #7) for Vitali's re-review — see git log for the exact commit.

- **2026-09-30**: Chapter 8 final verification. User reported PR #9 approved + merged,
  post-merge CI/CD green, `/query` tested live, feature branch deleted. Independently
  re-verified all of it (see Chapter 8 "Final verification" block): PR #7/#9 review history
  via `gh api`, all 4 of Vitali's PR #7 inline comments confirmed resolved, CI/CD runs,
  Cloud Run revision `00009` deployed by `github-deployer`, live `/health` + `/query`,
  local ruff/format/ty clean, branch protection rule read back from the API. **Chapter 8
  and the CI/CD course are complete**; only the optional live "rejected direct push" demo
  remains un-run. Later same day: user deleted all stale branches — confirmed only `main`
  remains locally and on `origin`, no open PRs.

- **2026-11-02**: Post-course infra change (not a lesson), from a GCP cost audit. Artifact
  Registry held 11 stale ~1.24 GB images (£0.89 in Oct); cleaned up + cleanup policy added
  (delete untagged >1d, keep most recent 1). Then, at the user's request (Option A, chosen
  over a selective bake): removed the Dockerfile's `hf download` step, which pulled the
  *whole* HF repo (870 MB layer: onnx/openvino/tf/rust/.bin). The app now downloads only the
  ~90 MB it needs from the HF Hub at cold start (`KnowledgeBase` already used the Hub id, so
  no Python change). Supersedes Chapter 5's bake-at-build decision. Verified: pytest 7/7;
  candidate image 395 MB (was 1,260 MB); no-traffic revision `rag-demo-api-00011-sir` (tag
  `candidate`) started in ~63 s, `/health` 200, peak memory 76% of 1 GiB (was 74%). `/query`
  returns 500 on BOTH candidate and production: OpenAI 401 invalid key — pre-existing, the
  `OPENAI_API_KEY` GitHub secret (set 2026-08-28) needs rotating. Not yet committed/PR'd.
  After CD deploys the merge, traffic must be promoted with
  `gcloud run services update-traffic rag-demo-api --to-latest` (the `--no-traffic` candidate
  deploy pins traffic), then remove the `candidate` tag/revision/image tag.
- **2026-11-03**: Released. PR #11 approved (`sennettleung`), squash-merged `37afbbf`; CI +
  CD green. CD deployed `rag-demo-api-00012-9ds` (by `github-deployer`, image 385 MB);
  promoted with `update-traffic --to-latest` (traffic follows LATEST again, so future CD
  deploys go live automatically) and removed the `candidate` tag. Deleted revisions
  `00010`/`00011`, the `:candidate` image and the old 1.26 GB image — registry now holds only
  `latest`. Live `/health` 200; `/query` still 500 (OpenAI 401) until the
  `OPENAI_API_KEY` secret is rotated and CD redeploys. GCP billing: Nov month-to-date £0.01
  (was ~£0.72/day in Oct).

## Resuming a session

**Two courses exist in this file — both are now complete** (RAG course 2026-08-20; CI/CD course
2026-09-30, bar the optional rejected-push demo in Chapter 8). No required next step — ask the
user what they want to do next.

1. Check the active course's checkbox list (RAG course: "Progress against the plan"; CI/CD course:
   "COURSE 2" section) to see the last completed step.
2. Re-read the actual files (RAG: `src/rag_demo/`; CI/CD: also check for `tests/`, `.github/`,
   `Dockerfile`, `pyproject.toml` lint config as relevant) to confirm what's really there — this
   file is a summary, not a substitute for reading the code.
3. Pick up teaching from the first unchecked `[ ]` item, in the same style: explain, skeleton,
   let the user implement, review, verify by running + inspecting output.
