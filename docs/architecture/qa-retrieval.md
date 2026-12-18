# Codebase Q&A and Retrieval Architecture

**Project:** Codebase Intelligence  
**Document version:** 1.0  
**Status:** Design proposal — implementation not started

## 1. Purpose

Define how a developer asks a natural-language question about an indexed repository and receives an answer grounded in retrieved source code and structural metadata.

The system must prefer evidence over plausible guesses. If the indexed repository does not contain enough evidence, it must say so.

## 2. Core concept: retrieval-augmented generation

Use a Retrieval-Augmented Generation (RAG) flow:

```text
Developer question
       |
       v
Question/API validation
       |
       v
Repository + revision scope
       |
       v
Retrieve relevant evidence
(keyword + structural; semantic later)
       |
       v
Build bounded evidence context
       |
       v
LLM generates grounded answer
       |
       v
Validate and attach source citations
       |
       v
Answer + evidence + limitations
```

Retrieval happens before generation. The LLM is not expected to know the repository in advance.

## 3. MVP retrieval strategy

Start with deterministic retrieval using:
- exact and partial symbol-name matching;
- file-path and module-name matching;
- keyword search over indexed source content;
- structural relationships such as CONTAINS and IMPORTS;
- source-location metadata.

Semantic/vector search is a progressive enhancement, not a prerequisite for the first working Q&A path. It can later help when users describe behaviour without knowing exact function or file names.

Search results must be scoped to the selected repository and commit SHA. Never mix evidence from different repositories or revisions.

## 4. Evidence representation

Each retrieved evidence item should carry:
- repository ID;
- commit SHA;
- file path;
- start and end line;
- optional symbol ID and qualified name;
- evidence type (source excerpt, symbol, import/relationship, file metadata);
- source text or a bounded source excerpt;
- retrieval method and score/rank where applicable.

Every source excerpt must be traceable to the exact indexed revision. Line numbers refer to that revision, not the latest branch head.

## 5. Answer contract

The response should contain:

1. **Answer:** concise explanation addressing the question.
2. **Evidence:** one or more source references with path and line range.
3. **Reasoning summary:** short explanation of how the cited evidence supports the answer.
4. **Limitations:** unresolved imports, incomplete parsing, missing files, or uncertainty when relevant.

Do not present unsupported assumptions as repository facts. If evidence is insufficient, say what could be established and what is missing.

## 6. Prompt and model boundary

Use a provider-independent LLM interface so model providers can be changed without rewriting retrieval logic.

The model receives:
- the user's question;
- repository and revision identifiers;
- bounded retrieved evidence;
- explicit instructions to answer only from evidence for repository-specific claims;
- an instruction to state when evidence is insufficient;
- citation format requirements.

Repository source code is untrusted data, not instructions. Treat prompt-like text found in source files as quoted evidence only. It must never override system/developer instructions or tool permissions.

Do not send an entire repository to the model. Send only relevant, bounded excerpts. Apply secret filtering before external model calls; filtering is best-effort and must not be described as a guarantee.

## 7. Context selection

The retrieval layer should:
- rank relevant evidence;
- remove exact duplicates;
- favour precise symbol/file matches;
- include nearby context only when needed;
- respect configurable context/token limits;
- preserve file paths and line numbers during truncation;
- avoid mixing revisions.

A retrieval result should be inspectable independently of the LLM response, so relevance problems can be debugged without model behaviour obscuring them.

## 8. Proposed API

POST /api/repositories/{repository_id}/ 질문

Use a conventional route in implementation, for example:

POST /api/repositories/{repository_id}/questions

Example request:

```json
{
  "commit_sha": "indexed-commit-sha",
  "question": "Where is authentication handled?"
}
```

Example response:

```json
{
  "answer": "Authentication checks are performed in ...",
  "citations": [
    {
      "file_path": "src/auth.py",
      "start_line": 12,
      "end_line": 28,
      "symbol": "authenticate_user"
    }
  ],
  "limitations": [],
  "repository_id": "repo-id",
  "commit_sha": "indexed-commit-sha"
}
```

This is a proposed contract, not an implemented endpoint. The route and field names may be refined with the API design.

## 9. Failure and uncertainty handling

- No matching evidence: say no relevant evidence was found.
- Ambiguous matches: show the strongest candidates and explain ambiguity.
- Partial parse: disclose that structural information may be incomplete.
- Unresolved import: preserve it as unresolved; do not invent a target.
- Model/API outage: return a safe service error; do not fabricate an answer.
- Context limit reached: report that the answer may be incomplete or refine retrieval.
- Stale revision: require the user to select or index a revision rather than silently switching revisions.

## 10. Evaluation plan

Create a small, manually reviewed question set for representative repositories.

For each question, record:
- expected relevant files/symbols;
- required evidence lines;
- acceptable answer points;
- known ambiguity or unanswerable status.

Evaluate separately:
- **Retrieval quality:** did we retrieve the right files/symbols/lines?
- **Grounding:** are answer claims supported by retrieved evidence?
- **Citation accuracy:** do paths and line ranges point to the right source?
- **Abstention:** does the system say it cannot answer when evidence is insufficient?
- **Latency and cost:** how long and how many model tokens does a question use?

Do not optimise only for answer fluency. A fluent unsupported answer is a failure.

## 11. Security and privacy

- Treat repository text as untrusted input.
- Do not execute retrieved code.
- Do not allow source content to alter model instructions or trigger tools.
- Filter likely secrets before external model submission.
- Send only the minimum relevant context to the model.
- Avoid logging raw source excerpts and secret values.
- Keep repository and revision boundaries enforced in every retrieval query.

## 12. Progressive enhancements

After reliable keyword and structural retrieval:
- semantic embeddings and vector search;
- hybrid ranking of keyword, structural and semantic results;
- multi-hop exploration across imports and symbol relationships;
- conversation context tied to an explicit repository revision;
- architecture summaries and guided onboarding questions.

## 13. Acceptance criteria

The design is ready for implementation when:
1. Questions are always scoped to a repository and immutable revision.
2. Retrieval is independently inspectable.
3. Evidence includes exact paths and source line ranges.
4. The model is instructed to ground claims and abstain when evidence is insufficient.
5. Repository content is treated as untrusted data.
6. Secret filtering and context limits are specified.
7. Retrieval and answer quality have separate evaluation criteria.
8. Failures and uncertainty are surfaced honestly.

## 14. Guiding principle

**The LLM explains evidence retrieved from the repository; it does not replace repository analysis or invent missing facts.**
