# User Profiling Lambda Process (No-Code Outline)

## 1. Purpose

Define a Lambda that:

1. Stores and updates `UserProfile` in a DynamoDB single-table design.
2. Evaluates recent chatbot-user conversation for new or updated signals.
3. Uses repository Markdown specs as prompt context for LLM decisions.
4. Detects missing profile topics and writes focus guidance for chat-completion Lambda.

This flow follows the repository source-of-truth order in `README.md`.

## 1.1 Existing Repository Constraint (Mandatory)

Implementation must extend the existing profile repository in the codebase, not replace it.

1. Reuse existing `ProfileRepository` and the current DynamoDB connector contract from `../connector/dynamodb` (`getDynamoHelper`, `DynamoDBHelper`, `ProfileRecord`).
2. Keep current key contract:
   - `PK = USER#<user_id>`
   - `SK = PROFILE#CURRENT` for active profile
   - `SK = BLOCK#<blocked_user_id>` for block records
3. Do not create a parallel profile table or a second profile repository abstraction.
4. Add new profiling-lambda read/write capabilities by updating the existing repository.

## 2. Required Spec Inputs (Markdown as Prompt Sources)

The Lambda loads these files as controlled context:

1. `profile_schema.md`
2. `signal_detection.md`
3. `conversation_strategy.md`
4. `profiling_stages.md`
5. `profiling_structure.md` (optional for reporting consistency)
6. `topics/<topic_id>/_overview.md`
7. `topics/<topic_id>/keywords/_index.md` (if exists)
8. `topics/<topic_id>/keywords/*.md`

Prompt usage rule:

- LLM Call 1 (topic detection): use only topic list + minimal schema context.
- LLM Call 2 (update decision): use selected topic overview + keyword docs + signal rules + current topic slice from profile.

## 3. DynamoDB Single-Table Model (Extend Existing ProfileRepository)

Use one table (example: `profile`) with `PK` + `SK`.

Primary access pattern: all user profile data under one partition.

- `PK = USER#<user_id>`

Item types:

1. Existing profile aggregate (already in repository)
- `SK = PROFILE#CURRENT`
- Contains canonical profile fields from `profile_schema.md`:
  - `schema_version`, `profile_score`, `profile_stage`, `profile_ready`
  - `covered_topics`, `total_topics`, `quality_flags`
  - optional `focus_topics` for chat-completion guidance
2. Existing block item (already in repository)
- `SK = BLOCK#<blocked_user_id>`
- Unchanged behavior for block list operations
3. Optional topic aggregate extension
- `SK = TOPIC#<topic_id>`
- Contains `coverage`, `signal_count`, `conflict_flag`, `last_updated`
4. Optional keyword aggregate extension
- `SK = TOPIC#<topic_id>#KEYWORD#<keyword_id>`
- Contains `weight`, `confidence`, `signal_count`, `last_updated`
5. Optional signal event extension (append-only)
- `SK = SIGNAL#<timestamp>#<signal_id>`
- Contains `source`, `strength`, `context`, `topic_id`, `keyword_id`, linkage to message/session
6. Optional processing idempotency extension
- `SK = EVENT#<conversation_turn_id>`
- Prevents duplicate updates on retries

Repository compatibility rule:

1. `PROFILE#CURRENT` remains the canonical profile used by existing `getProfile` / `upsertProfile`.
2. Optional `TOPIC#`, `KEYWORD#`, `SIGNAL#`, `EVENT#` items can be added only through new methods in the same `ProfileRepository`.
3. If optional items are not enabled, all topic/keyword/signal state is persisted inside `profile` JSON of `PROFILE#CURRENT`.

## 4. Lambda Trigger Contract

Input event should include:

1. `user_id`
2. `conversation_turn_id` (idempotency key)
3. `recent_conversation` (last N messages, role-tagged)
4. `message_timestamp`
5. Optional `session_id`

## 5. End-to-End Processing Flow

### Step 0: Idempotency and baseline read

1. Check `EVENT#<conversation_turn_id>`.
2. If exists, return previous result (no double signal write).
3. Read `PROFILE#CURRENT` using the existing repository method (`getProfile`).
4. If optional item extensions are enabled, read related `TOPIC#`/`KEYWORD#` items.
5. If profile does not exist, initialize using `profile_schema.md` + `profiling_stages.md` (`profile_stage = init`).

### Step 1: LLM Call 1 - detect main topic of recent conversation

Prompt context:

1. Topic IDs and names (16 fixed IDs from `profile_schema.md`)
2. Short rule set for single-topic routing
3. `recent_conversation`

Expected structured output:

1. `matched`: `true|false`
2. `topic_id`: one of 16 IDs if matched
3. `topic_confidence`: `0.0-1.0`
4. `evidence_spans`: short text snippets from conversation

Decision gate:

- If `matched = false` or confidence below threshold, skip signal update and go to missing-topic evaluation only.

### Step 2: Load selected topic Markdown context

If topic matched:

1. Load `topics/<topic_id>/_overview.md`.
2. Load `topics/<topic_id>/keywords/_index.md` if present.
3. Load all `topics/<topic_id>/keywords/*.md` (or only candidate keyword files if pre-filtering is used).
4. Load global rule snippets from:
  - `signal_detection.md` (strength, consistency, conflict logic)
  - `profile_schema.md` (field constraints, normalization rule)

### Step 3: LLM Call 2 - decide profile updates

Prompt context:

1. Selected topic markdown content
2. Current topic + keyword state from DynamoDB
3. Recent conversation
4. Signal and confidence rules from `signal_detection.md`

Expected structured output:

1. `should_update_profile`: `true|false`
2. `signals_to_create`: list of `{topic_id, keyword_id, strength, context, confidence_hint}`
3. `signals_to_adjust`: list for existing keyword confidence/weight tuning
4. `conflict_detected`: `true|false` with opposing keyword pairs
5. `needs_followup`: clarifying question intent if uncertainty is high

### Step 4: Deterministic profile mutation layer

Apply updates with deterministic business rules (not free-form generation):

1. Update canonical profile data in `PROFILE#CURRENT` through existing repository update flow.
2. If event-item extension is enabled, create `SIGNAL#...` items for accepted signals.
3. Increment `signal_count` in topic/keyword aggregates (either nested profile JSON or optional aggregate items).
4. Update keyword `weight` and `confidence` following `signal_detection.md`.
5. Normalize each updated topic so `SUM(keyword.weight) = 1.0` for active topics.
6. Apply conflict handling and set `topic.conflict_flag` when needed.
7. Recompute topic `coverage`.

### Step 5: Recompute profile-level fields

1. `covered_topics` from topic signal presence.
2. `profile_score` using canonical formula in `profile_schema.md`:
   - `(covered_topics / total_topics) * 0.8 + average_coverage * 0.2`
3. Re-evaluate `quality_flags` (`LOW_COVERAGE`, `HIGH_CONTRADICTION`, `STALE_PROFILE`, `SENSITIVE_GAP`).
4. Re-evaluate `profile_stage` and `profile_ready` using `profiling_stages.md` + ready criteria in `profile_schema.md`.

### Step 6: Evaluate missing topics and write focus guidance

Goal: help chat-completion Lambda ask better next questions.

1. Identify missing/weak topics:
   - no signal yet
   - low `coverage`
   - low dominant keyword `confidence`
   - unresolved conflict topics
2. Score candidates with `conversation_strategy.md` priority logic:
   - lower coverage first
   - lower confidence first
   - critical topics weighted higher (`04`, `05`, `08`, `09`, `14`, `16`)
   - include recency gap
3. Write `focus_topics` into `PROFILE#CURRENT` (or separate planning item) with:
   - `topic_id`
   - `reason`
   - `priority_rank`
   - optional safe prompt hint
4. Apply sensitive-topic protocol for `14`, `15`, `16` (ask softly, only when context allows).

### Step 7: Persist atomically

Use transactional write for:

1. Updated `PROFILE#CURRENT` item (required)
2. Updated topic/keyword aggregates (if optional item extension is enabled)
3. New signal events (if optional item extension is enabled)
4. Idempotency marker item (if optional item extension is enabled)

If transaction fails, return retryable error without partial logical success.

### Step 8: Output for downstream lambdas

Return a compact result payload for chat-completion orchestration:

1. `user_id`
2. `profile_updated` (`true|false`)
3. `detected_topic` (or null)
4. `new_signals_count`
5. `profile_score`
6. `profile_stage`
7. `focus_topics` (top K priorities)
8. `needs_followup` hint (if LLM Call 2 flagged ambiguity)

## 6. Prompt Construction Rules

1. Keep prompts bounded to recent conversation window and one topic at a time.
2. Include only necessary Markdown sections to control token cost.
3. Force structured JSON output schema in both LLM calls.
4. Reject invalid IDs (topic/keyword not defined in Markdown files).
5. Never let LLM directly write DynamoDB fields; LLM proposes, deterministic layer commits.

## 6.1 Repository Update Scope (What Must Be Added)

The profiling Lambda should be implemented by expanding the existing `ProfileRepository` contract with profiling-oriented operations.

1. Keep existing methods unchanged:
   - `getProfile`
   - `upsertProfile`
   - `putBlock`
   - `listBlocks`
2. Add methods for profiling lifecycle:
   - turn-level idempotency check/write
   - profile-slice update helpers (topics, keywords, quality flags, focus topics)
   - optional append-only signal persistence
3. Keep TTL strategy consistent with existing profile lifecycle unless product requirements define separate retention for signal events.

## 7. Reliability and Governance

1. Version prompts with `schema_version` and prompt template version.
2. Log source files used for each decision (`topic_id`, file list hash).
3. Store evidence snippets for audit (`Signal.context`).
4. Enforce confidence thresholds before creating strong profile mutations.
5. Add fallback: if LLM fails, keep profile unchanged and only refresh missing-topic focus plan.

## 8. Minimal Sequence Summary

1. Read profile + check idempotency.
2. LLM #1 classifies main topic from 16-topic list.
3. Load matched topic markdown + signal rules.
4. LLM #2 decides signal/profile update necessity.
5. Apply deterministic update + normalization + conflict logic.
6. Recompute profile score/stage/readiness/quality flags.
7. Compute missing-topic focus list for chat-completion Lambda.
8. Persist transaction and return downstream payload.
