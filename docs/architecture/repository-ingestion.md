# Repository Ingestion Architecture

**Project:** Codebase Intelligence  
**Document version:** 1.0  
**Status:** Approved design baseline — implementation not started  
**Decision:** GitHub commit-pinned source archive as the primary retrieval mechanism

## 1. Purpose

Define how Codebase Intelligence accepts a public GitHub repository, resolves a stable revision, retrieves its source snapshot, safely extracts and filters files, and records an ingestion result for downstream code analysis.

The first version analyses Python and TypeScript repositories. This document describes architecture and contracts, not implementation.

## 2. Goals and non-goals

### Goals

- Accept a public GitHub repository and selected branch/ref.
- Resolve the selected ref to an immutable commit SHA.
- Retrieve a source archive for that exact commit.
- Safely extract files into an isolated temporary workspace.
- Apply deterministic file inclusion/exclusion and size limits.
- Persist repository, revision, file-manifest, and job metadata.
- Make ingestion idempotent for a repository revision.
- Expose job status and actionable failure information.

### Non-goals for the first version

- Cloning Git history or preserving .git metadata.
- Analysing commit history or performing arbitrary Git operations.
- Private repository access.
- Runtime execution of repository code.
- Full parsing or symbol extraction during ingestion.
- Guaranteeing discovery of dynamic/runtime dependencies.
- Supporting every programming language.

## 3. Retrieval decision and trade-offs

### Selected: GitHub API metadata + commit-pinned source archive

The system first resolves repository identity and the selected ref using GitHub metadata/API operations. It obtains the immutable commit SHA, then requests a source archive for that SHA.

The archive is treated as untrusted input. It is downloaded to a bounded temporary location, validated, safely extracted, filtered, and discarded according to retention policy.

### Why this approach

- The product needs a source snapshot, not a Git working history.
- A single archive request is generally more efficient than fetching many files individually.
- Commit pinning makes the analysed source reproducible.
- It avoids managing Git subprocesses and full .git directories in the ingestion service.
- It creates a clear boundary between GitHub access and source analysis.

### Trade-offs and limitations

- Archives do not contain Git history or normal .git metadata.
- Large repositories can still produce large downloads and extraction workloads.
- Archive layouts and API behaviour must be handled defensively.
- Incremental indexing cannot rely on archive retrieval alone to identify changed files; a later design can use commit comparison APIs or Git metadata.
- API rate limits, timeouts, network failures, and archive availability must be handled.
- Public repository content is still untrusted and may contain secrets, malicious filenames, or intentionally oversized data.

### Alternatives considered

| Approach | Advantages | Disadvantages | Decision |
|---|---|---|---|
| GitHub source archive | Efficient snapshot retrieval; no Git history overhead | No history; archive safety and size controls required | Selected |
| Git clone | Full Git metadata; useful for history and diff analysis | More disk, process and sandbox complexity | Deferred |
| GitHub API file-by-file | Selective retrieval and precise file access | Many requests, rate limits and pagination complexity | Not primary; useful for targeted metadata/file access |

## 4. High-level architecture

```text
Web Client
   |
   | POST repository + branch/ref
   v
FastAPI Repository API
   |
   | validate request and repository URL
   v
Repository Service
   |
   +----> GitHub Metadata Connector
   |          |
   |          +---- resolve owner/repo/default branch
   |          +---- resolve selected ref to commit SHA
   |
   +----> Ingestion Job Store (MongoDB)
              |
              | enqueue job
              v
        Background Worker
              |
              +---- download archive for exact commit SHA
              |
              +---- enforce compressed-size/time limits
              |
              +---- validate archive entries
              |
              +---- safely extract to isolated temp workspace
              |
              +---- filter files and build manifest
              |
              +---- calculate file hashes and metadata
              |
              +---- persist manifest and ingestion summary
              |
              +---- cleanup temporary files
              |
              v
        Ingestion completed
              |
              v
        Structural Analysis (later stage)
```

The API request should return a job identifier quickly. Downloading and extraction must not run inside a long-lived HTTP request.

## 5. End-to-end ingestion sequence

1. Client submits repository URL and optional branch/ref.
2. API validates the URL and normalises owner/repository identity.
3. Service confirms that the repository is public and accessible.
4. Service resolves the selected branch/ref to an immutable commit SHA.
5. Service checks whether that repository + commit revision has already been ingested successfully.
6. Service creates or reuses an idempotent ingestion job and returns its ID.
7. Worker downloads the archive for the exact commit SHA.
8. Worker checks compressed size, download duration, content type and archive validity.
9. Worker validates every archive path and entry before extraction.
10. Worker extracts into a unique, isolated temporary directory.
11. Worker applies directory, extension, binary, generated-file and size filters.
12. Worker builds a deterministic file manifest with relative path, detected language, byte size and content hash.
13. Worker persists the manifest and ingestion summary, associated with repository and commit SHA.
14. Worker marks the job completed and cleans up temporary data.
15. Client polls job status and can retrieve the ingestion summary.

## 6. Repository and revision identity

Repository identity and source revision must be separate concepts.

- Repository identity: canonical GitHub host + owner + repository name.
- Revision identity: immutable commit SHA.
- Ingestion identity: repository identity + commit SHA + ingestion pipeline version.

A branch name is mutable and must never be used as the sole identifier for indexed content.

All files, symbols, relationships, chunks and analysis outputs created later must be traceable to a specific repository revision.

## 7. File filtering policy

### Initial supported source extensions

- Python: .py, .pyi
- TypeScript: .ts, .tsx

Additional extensions such as declaration files or configuration files can be considered when their role in analysis is specified.

### Initial directory exclusions

- .git/
- node_modules/
- dist/
- build/
- __pycache__/
- .venv/
- venv/
- common generated and dependency-cache directories

The exclusion list should be centralised and configurable. Do not scatter filtering rules throughout the codebase.

### File-level exclusions

- Binary and non-text files.
- Files exceeding the configured per-file limit.
- Empty or unsupported files where they add no value.
- Generated bundles and minified output, where detectable.

### Manifest fields

Each accepted file should have at least:

- repository ID
- commit SHA
- normalised relative path
- detected language
- byte size
- content hash
- inclusion status
- exclusion reason, when excluded
- ingestion pipeline version

The manifest should make it possible to explain why a file was or was not processed.

## 8. Archive and extraction security

Treat the archive and every entry as untrusted.

Required controls:

- Allow only expected GitHub archive hosts and HTTPS.
- Do not accept arbitrary user-provided archive URLs.
- Validate redirects and final destinations to prevent SSRF.
- Enforce connection timeout, total download timeout and compressed-byte limit.
- Enforce maximum number of archive entries.
- Enforce per-file and total extracted-byte limits.
- Enforce compression-ratio limits to reduce zip-bomb risk.
- Reject absolute paths, parent traversal (..), drive-letter paths and paths escaping the extraction root.
- Reject or safely ignore symlinks and special filesystem entries.
- Normalise paths and handle duplicate archive entries deterministically.
- Extract into a unique temporary directory with least-privilege permissions.
- Never execute repository code during ingestion.
- Clean temporary files on success, failure, cancellation and worker restart where possible.
- Avoid logging source contents, credentials or secret values.

Secrets scanning/filtering should be applied before content is sent to an external model provider. Detection is best-effort and does not guarantee that all secrets are found.

## 9. Job lifecycle

Suggested states:

- PENDING
- RESOLVING_REVISION
- DOWNLOADING
- VALIDATING_ARCHIVE
- EXTRACTING
- FILTERING
- PERSISTING
- COMPLETED
- FAILED
- CANCELLED

A job record should include:

- job ID
- repository ID
- requested ref
- resolved commit SHA
- status
- progress stage
- created/started/completed timestamps
- attempt count
- retryability
- structured error code and safe message
- pipeline version
- summary counts

Do not store secrets or raw source contents in job error messages.

## 10. Retry and idempotency

Retry only transient failures such as temporary network errors, rate limits, or upstream service errors. Use bounded retries with exponential backoff and jitter, respecting GitHub rate-limit and retry guidance.

Do not automatically retry permanent failures such as invalid repository, unsupported archive, unsafe archive path, or configured size-limit violations.

Idempotency key:

repository_id + commit_sha + ingestion_pipeline_version

A repeated request for a successfully ingested revision should reuse the existing result rather than create duplicate file records. A failed job may be retried under a controlled attempt policy.

Persistence should use unique indexes or equivalent constraints to prevent duplicate manifest records for the same revision and path.

## 11. Initial MongoDB data model

### repositories

- _id
- provider (initially GitHub)
- owner
- name
- canonical_url
- default_branch
- visibility
- created_at
- updated_at

Unique identity should include provider/host, owner and repository name.

### repository_revisions

- _id
- repository_id
- commit_sha
- requested_ref
- pipeline_version
- status
- file_count
- included_file_count
- excluded_file_count
- total_included_bytes
- created_at
- completed_at

Unique index: repository ID + commit SHA + pipeline version.

### ingestion_jobs

- _id
- repository_id
- requested_ref
- commit_sha
- status
- stage
- attempt_count
- retryable
- error_code
- error_message
- timestamps

Indexes should support job lookup by ID, repository and status.

### repository_files

- _id
- repository_id
- commit_sha
- path
- language
- size_bytes
- content_hash
- included
- exclusion_reason
- optional content storage/reference, subject to retention design

Unique index: repository ID + commit SHA + path.

The precise choice between storing source content in MongoDB and retaining it in temporary/object storage is a separate data-retention and scale decision. Do not assume unlimited source content belongs in MongoDB.

## 12. API contract proposal

### Submit ingestion

POST /api/repositories

Example request:

```json
{
  "repository_url": "https://github.com/owner/repository",
  "ref": "main"
}
```

The service resolves the ref to a commit SHA and schedules work.

Example response:

```json
{
  "repository_id": "repo-id",
  "revision_id": "revision-id",
  "job_id": "job-id",
  "commit_sha": "resolved-commit-sha",
  "status": "PENDING"
}
```

### Check job status

GET /api/jobs/{job_id}

Returns status, stage, timestamps, safe error details and summary counts when available.

### Retrieve ingestion summary

GET /api/repositories/{repository_id}/revisions/{commit_sha}

Returns revision metadata and file-manifest summary.

These are proposed contracts, not implemented endpoints. Authentication and user ownership rules must be designed before exposing repository data to multiple users.

## 13. Error handling

| Failure | Handling |
|---|---|
| Invalid URL or unsupported host | Reject before scheduling |
| Repository not found or inaccessible | Return safe validation error |
| Ref cannot be resolved | Mark permanent failure |
| GitHub rate limit | Respect reset/retry guidance |
| Network timeout | Bounded retry |
| Archive too large | Permanent failure for current limits |
| Invalid or malformed archive | Permanent failure |
| Unsafe archive path | Reject archive; do not extract |
| Extraction limit exceeded | Stop extraction and clean temporary data |
| Database temporary outage | Retry persistence safely |
| Worker interruption | Recover job using lease/heartbeat and idempotent processing |

The worker should use leases or equivalent ownership/heartbeat mechanisms so two workers do not process the same job concurrently without coordination.

## 14. Observability

Record structured events for:

- job created
- revision resolved
- archive download started/completed
- archive validation result
- extraction completed
- files included/excluded
- persistence completed
- retry scheduled
- job failed/completed

Useful metrics:

- ingestion duration
- archive bytes downloaded
- extracted bytes
- number of archive entries
- included/excluded file counts
- failure rate by error code
- retry count
- processing time per stage

Do not log repository source contents, credentials, or secret values.

## 15. Acceptance criteria

The design is ready for implementation when:

1. Repository and revision identity are clearly defined.
2. Archive retrieval is pinned to an immutable commit SHA.
3. File inclusion/exclusion rules are explicit.
4. Download, archive and extraction limits are defined as configurable policy.
5. Archive traversal and decompression risks are addressed.
6. Job states, retry policy and idempotency are specified.
7. MongoDB entities and uniqueness requirements are documented.
8. Proposed API request/response contracts are reviewed.
9. Error handling and observability requirements are documented.
10. No repository code is executed during ingestion.

## 16. Deferred decisions

The following must be resolved in later design reviews:

- Exact numerical size, entry-count, timeout and compression-ratio limits, informed by benchmark repositories.
- Source content retention: MongoDB, object storage, or temporary-only.
- Exact worker/queue technology.
- Authentication and multi-user ownership model.
- Private repository support.
- Incremental indexing strategy using commit comparisons.
- Cancellation and cleanup semantics under worker crashes.
- Whether large repositories need a streaming extraction pipeline.

## 17. Guiding principle

**Ingestion must produce a safe, deterministic, revision-pinned snapshot. It must not attempt to understand or execute the repository.**

Parsing, symbol extraction, dependency analysis, search and AI explanation are downstream responsibilities.
