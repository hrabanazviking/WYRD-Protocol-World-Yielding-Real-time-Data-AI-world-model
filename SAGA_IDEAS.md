# Sága's research and improvement ideas

**Sága | RuneForgeAI Research Skald**

Cumulative daily repository-specific proposals. These are suggestions from review, not implemented changes or executed tests. A date with no new qualifying proposal is not a statement about repository quality. Source revisions are identified where the original review recorded them.

## 2026-12-16

Head `038aea10`; scope: src/wyrdforge/events/intake.py and conflicts.py (general event modules only).

1. compute_digest: define canonical timestamp identity; compare offsets representing same instant.
2. compute_digest: property-test nested fact key-order invariance.
3. WorldEvent: distinguish reported from ingested time; replay a late event.
4. StoredEvent: pin versioned serialization; round-trip event identity across upgrades.
5. StateChangeRecord: distinguish empty change from unavailable evidence; compare diagnostics.
6. EventIntake: inject clock to test ordered ingestion deterministically.
7. extract_claim: distinguish no claim from unsupported shape; fixture both.
8. ConflictTracker: replay duplicated reports and require idempotent conflict creation.
9. ResolutionDecision: record durable evidence IDs; rehydrate without presentation labels.
10. MultiSourceApplier: verify independent-event permutations and deliberate contradiction ordering.

## 2026-12-17

1. In AwarenessQuery.feed_status, reject or explicitly label future-dated observations so clock skew is visible; test a sample offset ahead of now.
2. In AwarenessQuery.feed_status, use a feed-specific last-arrival heartbeat so old event replays do not imply live observation; test a replay after dropping the connector.
3. At notable_events, validate a nonnegative limit and define zero as no results; test limits of zero and one.
4. At _grade_history, retain structured grade-before/after rather than parsing prose, so wording changes cannot break history; test two transitions with renamed display labels.
5. In ConflictTracker._rank, name the final tie-break field in explain output; test equal authority and timestamps with different record IDs.
6. At ConflictTracker.consider, make repeated evaluation of the same stored event idempotent; check identical report, conflict and decision counts after replay.
7. At extract_claim, model explicit-claim and event-derived claims as separate variants, so callers can distinguish provenance; check each variant round-trips.
8. In EventIntake.for_entity, maintain an ordered entity-to-event-ID index to avoid full scans; compare against a scan oracle after imports and new events.
9. In EventIntake.from_dict, add round-trip validation of sequence and change-trace references, catching invalid exports early; compare original versus restored explanation ordering.
10. At apply_tactical_event, name and return a typed no-change outcome for unsupported kinds so callers can distinguish it from success; test an unrelated world event.

## 2026-12-18

1. `compute_digest`: document canonical timestamp and ordering behavior; compare equivalent synthetic inputs.
2. `EventIntake.ingest_many`: return per-input outcome with stable index; test duplicate mixed batch.
3. `EventIntake.for_entity`: compare indexed query with canonical scan on a fixed fixture.
4. `EventIntake.record_change`: preserve event and mutation times separately; verify reorder trace.
5. `EventIntake.explain`: add optional bounded result windows with omitted-count metadata; test page edges.
6. `extract_claim`: give distinct reasons when a report is unsupported versus irrelevant; test both.
7. `ConflictTracker._why_winner`: produce structured rationale codes before prose; snapshot tie cases.
8. `ConflictTracker.from_dict`: verify old and new serialized schemas round-trip same winner.
9. `AwarenessQuery.feed_status`: exercise phase boundary with a controlled clock; ensure freshness is stable.
10. `AwarenessQuery.notable_events`: add deterministic ordering for equal times; shuffle synthetic events.

## 2026-12-19

Default branch `development` at [`038aea105661`](https://github.com/hrabanazviking/WYRD-Protocol-World-Yielding-Real-time-Data-AI-world-model/tree/038aea1056617761f4560de2c639e7f7ec1c9d95); active.

1. `AwarenessQuery._grade_history`: compact adjacent identical grades for operators while retaining event counts; check synthetic repeated transitions.
2. `AwarenessQuery.active_combats`: emit freshness rationale per simulated encounter; test live, stale, and absent observation fixtures.
3. `AwarenessQuery.what_is_happening_now`: enforce a snapshot-wide observation timestamp in export; test an advancing fake clock.
4. `AwarenessQuery.threats`: table-test simulated grade threshold inclusivity; ensure exact threshold entries remain visible.
5. `ConflictTracker._rank`: display constituent comparison dimensions in diagnostics without altering winner; exercise a synthetic tie.
6. `ConflictTracker.reports`: expose query limits with visible total count; check repeated page reads.
7. `MultiSourceApplier.submit`: verify duplicate reports cannot increment simulated-world mutation counters; replay the same harmless event.

## 2026-12-20

Default branch `development` at [`038aea105661`](https://github.com/hrabanazviking/WYRD-Protocol-World-Yielding-Real-time-Data-AI-world-model/tree/038aea1056617761f4560de2c639e7f7ec1c9d95); active.

1. Separate proposed Bifrost adapters from adapters with a linked contract fixture in README.md; test that README status labels do not imply a documented design was already deployed.
2. `AwarenessQuery.notable_events`: define zero as an empty result and reject negative limits rather than applying unintended slice behavior; test zero, one and minus one.
3. `AwarenessQuery._grade_history`: carry a typed grade transition from the event layer instead of splitting diagnostic prose; verify a wording change preserves the same history.
4. `AwarenessQuery.what_is_happening_now`: pass one fixed intake view to its reporting helpers so counts and event lists use the same event generation; simulate one insertion during a report.
5. `AwarenessQuery.notable_events`: distinguish observation age from receipt age in the exported snapshot so delayed simulated events remain interpretable; test distinct clocks.

## 2026-12-21

Default branch `development` at [`038aea105661`](https://github.com/hrabanazviking/WYRD-Protocol-World-Yielding-Real-time-Data-AI-world-model/tree/038aea1056617761f4560de2c639e7f7ec1c9d95); active.

1. extract_claim: separate explicit typed payload claim from event-derived claim in its result metadata, making diagnostics interpretable; check two benign fixtures with the same semantic claim.
2. extract_claim: validate subject type before choosing the participant fallback, preventing malformed optional fields from overriding a legitimate participant; compare missing, blank and valid synthetic subjects.
3. WorldEvent.entity_ids: explicitly handle unsupported target_ids shapes rather than treating a single string as a character sequence; check singleton, list and null fixtures.
4. EventIntake.ingest: specify whether input events are snapshots or caller-owned mutable references; submit a harmless fixture then modify the originating record and check the declared retention behavior.
5. EventIntake.get: document and enforce whether returned objects are views or copies, so readers cannot accidentally modify recorded provenance; test parity with the read/list API.
6. ConflictTracker.consider: table-test explicit value equality versus appearance-only differences using harmless simulated labels, documenting whether normalization belongs upstream.
7. ResolutionDecision: define the no-claim case in a golden fixture so it cannot be confused with a winner whose action did not apply; verify serialization preserves the intended distinction.

## 2026-12-22

Default branch `development` at [`038aea105661`](https://github.com/hrabanazviking/WYRD-Protocol-World-Yielding-Real-time-Data-AI-world-model/tree/038aea1056617761f4560de2c639e7f7ec1c9d95); active.

1. AwarenessQuery.__init__: require positive stale and dead intervals, not merely an ordered pair, preventing an impossible freshness configuration; check negative, zero and ordinary positive intervals.
2. AwarenessQuery.feed_status: surface a distinct clock-skew diagnostic if receipt is in the future relative to the caller's clock, rather than silently treating negative age as live; verify a synthetic event just ahead of query time without treating it as evidence of a real incident.
3. AwarenessQuery.feed_status: add an explicit timezone-awareness contract on query clock input, preserving reproducible feed-age arithmetic; check a naive clock versus equivalent aware timestamps.
4. AwarenessQuery.what_is_happening_now: distinguish no recorded observations from an observed quiet simulation in its public report, avoiding an empty feed being interpreted as positive evidence of silence; compare empty intake and confirmed benign non-notable event fixtures.

## 2026-12-23

Default branch `development` at [`038aea105661`](https://github.com/hrabanazviking/WYRD-Protocol-World-Yielding-Real-time-Data-AI-world-model/tree/038aea1056617761f4560de2c639e7f7ec1c9d95); active.

1. register_component: resolve a missing _type_key from the declared model-field default rather than treating the field descriptor as a string; register a synthetic component using only a Literal default and check deserialization.
2. register_component: distinguish a duplicate registration of the same class from replacement of a different class claiming the same fictional type, preventing import order from silently changing the schema; test two local fixture classes.
3. _declared_schema_version: validate the declared default is a nonempty version string instead of coercing arbitrary sentinel objects into a version label; test a fixture class with a required field and one with a valid default.
4. registered_types: define a stable sort order for registry inventory output, allowing equivalent fictional component sets to compare across package-import order; register fixture classes in reverse orders and compare output.
5. SpatialGridIndex.__init__: reject duplicate entity IDs when constructing the snapshot so points and grid buckets cannot count the same fictional token twice; exercise a duplicate synthetic board coordinate fixture.
6. SpatialGridIndex.__init__: require a finite positive cell size; test NaN, positive infinity and a valid cell scale using abstract board positions.
7. SpatialGridIndex.within_radius: validate that inputs are finite before converting to integer cell bounds, making malformed coordinate data distinguishable from an ordinary empty result; test synthetic NaN and infinity fixtures.
8. SpatialGridIndex.nearest: accumulate examination metrics across expansion passes separately from final-pass metrics so simulated query-cost reports remain reproducible; test benign board tokens requiring more than one pass without changing result ordering.

## 2026-12-24

Default branch `development` at [`038aea105661`](https://github.com/hrabanazviking/WYRD-Protocol-World-Yielding-Real-time-Data-AI-world-model/tree/038aea1056617761f4560de2c639e7f7ec1c9d95); active.

1. integrations/pygame/wyrdforge/wyrd_pygame_helpers.py parse_response: parse JSON structurally rather than searching for a string field by regex, distinguishing nested decoys from the documented top-level response; test a fabricated object with top-level and nested response fields.
2. integrations/pygame/wyrdforge/wyrd_pygame_helpers.py parse_response: return a typed decoding status separately from the decoded text so a valid empty response differs from an invalid JSON body; check an empty string-valued response against a truncated fixture.
3. integrations/pygame/wyrdforge/wyrd_pygame_helpers.py to_facts: decode each array object independently by field name, avoiding field-order dependencies or accidental joining of neighboring records; vary key order and omit one field in a harmless two-item board-game fixture.
4. integrations/pygame/wyrdforge/wyrd_pygame_helpers.py build_query_body and related body builders: use one standard JSON serialization path for control characters and unicode rather than assembling strings separately; round-trip a fictional title and multiline dialogue containing punctuation and escaped characters.
5. integrations/pygame/wyrdforge/wyrd_pygame_helpers.py normalize_persona_id: define stable collision handling and empty-result policy separate from normalizing the display name, so two fictional game participants that normalize identically are not silently conflated; test punctuation-only names and two colliding fixture labels.
6. src/wyrdforge/hardening/backoff.py BackoffConfig.__post_init__: validate finite numeric delay and multiplier fields explicitly before computing sleeps, surfacing configuration errors at construction; compare NaN/infinity and normal finite synthetic settings.
7. src/wyrdforge/hardening/backoff.py BackoffConfig.delay_for: enforce the documented upper bound after adding jitter, so no scheduled delay exceeds the declared ceiling; test positive and negative jitter extremes with a deterministic random stub.
8. src/wyrdforge/hardening/backoff.py BackoffConfig.delay_for and compute_delays: use overflow-resistant saturation arithmetic for very large retry indices, allowing the known cap to be returned without computing an overflowing exponent; check only pure calculations for a large index and a small normal example.
9. src/wyrdforge/hardening/backoff.py retry_with_backoff: inject the sleep and random providers for unit tests, permitting deterministic retry schedules without waiting; use a no-op fake sleep with a callable failing twice before returning.
10. src/wyrdforge/hardening/backoff.py compute_delays: validate the requested retry count and distinguish zero from invalid negative or non-integral count, making preview behavior match the retry configuration contract; table-test synthetic counts.

## 2026-12-25

Default branch `development` at [`038aea105661`](https://github.com/hrabanazviking/WYRD-Protocol-World-Yielding-Real-time-Data-AI-world-model/tree/038aea1056617761f4560de2c639e7f7ec1c9d95); active.

1. ecs/system.py WorldRunner.add_system: define duplicate registration semantics explicitly (reject or idempotent) so one system does not receive multiple same-tick calls unintentionally; use a counter-only fake system.
2. ecs/system.py WorldRunner.add_system: publish registration only after successful attach or undo registration when attach fails, preventing a partially initialized fixture from being ticked later; simulate a failing attach with no external effects.
3. ecs/system.py WorldRunner.remove_system: distinguish detach failure from successful removal in a typed lifecycle result, so callers can diagnose uncertain cleanup; exercise a no-op detach stub raising an exception.
4. ecs/system.py WorldRunner.tick: use a fixed iteration snapshot or deferred list changes so a system callback adding/removing another system cannot skip or unexpectedly include work mid-tick; verify order with three harmless counter systems.
5. ecs/system.py WorldRunner.tick: validate finite nonnegative elapsed time before invoking any system, keeping a malformed time step from entering simulation; test zero, negative, NaN and ordinary positive fixture values.
6. ecs/system.py WorldRunner.tick_n: reject negative or nonintegral tick counts with explicit diagnostics rather than silently doing nothing or leaking a generic type error; exercise a table of fixture counts.
7. ecs/system.py System.component_interests: use an immutable per-class default and document whether empty interests means all or no matches; ensure two separate test subclasses cannot mutate another's declared interests.
8. hardening/normalization.py _strip_controls: align document and behavior on whitespace treatment (tabs currently removed despite comment implying replacement), preserving a known boundary between ordinary words; test invented labels separated by space, tab and newline.
9. hardening/normalization.py safe_persona_id: bound the byte input before decoding rather than decoding an arbitrarily large input before the character cap, documenting truncation around split multibyte sequences; compare bounded synthetic bytes and equivalent accepted UTF-8 text.
10. hardening/normalization.py safe_persona_id: define the advertised emoji-boundary behavior independently from ASCII decomposition, currently deleting symbols before separators are applied; test an invented two-word name with emoji between segments.

## 2026-12-26

Default branch `development` at [`038aea105661`](https://github.com/hrabanazviking/WYRD-Protocol-World-Yielding-Real-time-Data-AI-world-model/tree/038aea1056617761f4560de2c639e7f7ec1c9d95); active.

1. BoundedThreadPool.__init__: enforce non-Boolean integer worker and queue capacities before creating threads, preventing misconfigured bounds; test float, Boolean and valid capacities using a stub thread factory.
2. BoundedThreadPool.submit/shutdown: synchronize admission and closing state so work cannot be accepted after shutdown starts, keeping acknowledgment accurate; use a benign gated callback and synchronized test scheduler.
3. BoundedThreadPool.submit: count rejections caused by closing separately from full-queue drops so capacity and lifecycle diagnostics remain distinguishable; compare one of each in a local fixture.
4. BoundedThreadPool.shutdown: make repeated close calls idempotent instead of inserting another round of exit sentinels, avoiding stranded bookkeeping entries; verify unchanged queue state after a second close.
5. BoundedThreadPool.shutdown: validate finite nonnegative timeout before changing admission state, so invalid configuration does not unexpectedly close a live pool; test NaN, negative and zero values with a controlled stub.
6. BoundedThreadPool.shutdown: expose a structured outcome with worker exits, unfinished jobs and elapsed timeout, allowing callers to distinguish completed drain from deferred shutdown; compare a completed and blocked synthetic callback.
7. BoundedThreadPool.submit: check callable shape before acceptance and report an invalid request distinctly rather than counting an avoidable worker error later; test a noncallable and a harmless callable.
8. BoundedThreadPool._drain_queue: replace repeated fixed-period polling with a bounded completion notification coordinated with task completion, reducing idle wakes; benchmark a small local synthetic queue with equivalent timeout semantics.
9. BoundedThreadPool.__init__: stage worker startup and close already started workers on partial thread-start failure, preventing orphaned workers during setup; inject a failure on the second fake worker.
10. BoundedThreadPool metrics properties: provide one synchronized snapshot of submitted/completed/failed and outstanding work rather than relying on independent live reads; verify count reconciliation under controlled callback completion.

## 2026-12-27

Default branch `development` at [`038aea105661`](https://github.com/hrabanazviking/WYRD-Protocol-World-Yielding-Real-time-Data-AI-world-model/tree/038aea1056617761f4560de2c639e7f7ec1c9d95); active.

1. BackoffConfig.delay_for: reject negative or fractional attempt indices at the single-delay API, matching its documented zero-based integer contract rather than admitting a fractional exponential schedule; table-test invalid and valid indices.
2. retry_with_backoff: validate the supplied retryable exception tuple at the boundary before running a callable, so a configuration error does not hide a genuine dependency exception; check an invalid class and a valid exception family.
3. retry_with_backoff: define what happens when the retry observation callback itself fails, preserving the original dependency exception as causally linked evidence; compare a synthetic callback exception with a successful callback.
4. CircuitBreaker.call: associate each completion with the admission-state generation, so a slow call admitted before opening cannot be credited as a later recovery probe; use staggered synthetic calls across a fake-clock transition.
5. CircuitBreaker.call: bound concurrent trial admissions while half-open independently of consecutive success count, avoiding excess concurrent load on a recovering stub service; hold two mock calls at a barrier and verify the configured admission ceiling.
6. CircuitBreaker.__init__: reject nonfinite reset_timeout before storing it, preserving a meaningful elapsed-time transition; table-test infinity, NaN, zero and finite positive intervals.
7. CircuitBreaker.stats: include outstanding admitted calls and an explicit half-open probe progress field so lifetime totals reconcile even during overlapping synthetic requests; take a snapshot with a blocked mock call then after its completion.
8. CircuitBreaker.reset: report manual recovery transitions as distinct from timed or probe-confirmed recovery without erasing existing lifetime counts; compare an explicit reset and a successful fake probe under a controlled clock.

## 2026-12-28

Default branch `development` at [`898b25ac7c81`](https://github.com/hrabanazviking/WYRD-Protocol-World-Yielding-Real-time-Data-AI-world-model/tree/898b25ac7c8175b4028d5556b6986d48f0f38b64); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: src/wyrdforge/events/intake.py and hardening/normalization.py, cumulative proposal history.

1. src/wyrdforge/events/intake.py EventIntake.record_change: specify duplicate provenance-record handling for replayed normalized event applications and test identical event-change requests versus separate valid changes.
2. src/wyrdforge/events/intake.py apply_tactical_event: validate event-kind-specific field types before adding any fixture components, so malformed fields cannot leave partial state; test a harmless toy game event with missing required grade and compare unchanged world snapshot.
3. src/wyrdforge/events/intake.py apply_tactical_event: use one staged provenance/world mutation transaction or explicit compensating result, so injected trace-write failure cannot present an unrecorded state change as success; use inert toy component update and mocked record failure.
4. src/wyrdforge/events/intake.py apply_tactical_event: validate target_ids as a list of IDs rather than freely converting string into a list of characters; test synthetic string/list input and malformed-element rejection.
5. src/wyrdforge/hardening/normalization.py is_valid_persona_id: explicitly handle non-string type before len/regex, making predicate consistently boolean; table-test int, bytes, None, and valid toy string.
6. src/wyrdforge/hardening/normalization.py safe_persona_id: make unsupported input type handling explicit and symmetric with validation, avoiding obscure slice errors; table-test fabricated nontext input and valid UTF-8 string.

Limitations: Fictional simulated world-state/data contracts only, no tactical advice or execution; previously proposed normalization collision/byte cap/emoji boundary excluded.

## 2026-12-29

Default branch `development` at [`6e1bacfadf90`](https://github.com/hrabanazviking/WYRD-Protocol-World-Yielding-Real-time-Data-AI-world-model/tree/6e1bacfadf90e6b9902b11d56d2202c86ad374d7); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Code: hardening/pool.py, circuit_breaker.py, state_io.py; cumulative proposal ledger; generic simulated data/service contracts only; persistence/backup.py.

1. src/wyrdforge/hardening/pool.py BoundedThreadPool._worker_loop: define policy for a task raising a BaseException distinct from normal failures, preserving worker capacity or explicit depleted-worker status; test SystemExit in harmless dummy task.
2. src/wyrdforge/hardening/circuit_breaker.py CircuitBreaker._on_success: track originating breaker epoch/state for each admitted call so earlier closed calls cannot count as half-open probes; test slow success arriving after unrelated trip.
3. src/wyrdforge/hardening/state_io.py connect_state_db: close the newly opened connection if any pragma initialization fails, preserving descriptor limits. Mock a failed setup step and verify cleanup.
4. src/wyrdforge/hardening/state_io.py connect_state_db: verify effective WAL mode/synchronous/foreign-key/busy-timeout readbacks and prevent conflicting extra pragmas from silently undoing common durability configuration. Test inert disposable database and unsupported journal configuration.
5. src/wyrdforge/hardening/state_io.py quarantine_file: distinguish partially moved sidecars from complete quarantine with a recoverable manifest and retained original bytes; inject second-move fault on disposable files and verify no false successful result.
6. src/wyrdforge/persistence/backup.py BackupManifest.from_dict: validate each store entry container and required field types before numeric conversion, rejecting bool/fractional metadata with BackupError. Table-test malformed and valid fictional manifests.
7. src/wyrdforge/persistence/backup.py load_manifest: enforce exactly one entry per required store instead of only set equality, avoiding ambiguous lookup when duplicate names appear. Test duplicate, missing and valid manifests.
8. src/wyrdforge/persistence/backup.py create_backup: build in a unique staging bundle with an explicit incomplete state, then publish manifest only after all checks, avoiding interference between concurrent or previously interrupted runs. Use synthetic copies and injected failure at second store.
9. src/wyrdforge/persistence/backup.py _probe_db: use a properly escaped file URI so ordinary filenames containing URI reserved characters open intended fixture in read-only mode. Test filenames with spaces and question-mark characters on supported filesystem.
10. src/wyrdforge/persistence/backup.py _check_store_names: validate that three normalized paths are distinct physical store targets before any backup or restore; test alias paths to one toy DB and three separate files.

Limitations: No tactical/physical control analysis, execution, service or repository changes.


## 2026-12-30

Default branch `development` at [`b62a2a84a0c0`](https://github.com/hrabanazviking/WYRD-Protocol-World-Yielding-Real-time-Data-AI-world-model/tree/b62a2a84a0c07dd50bf2e80bca128ac8be0ab25f); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Static source review: src/wyrdforge/services/attribution.py, src/wyrdforge/services/self_correction.py, src/wyrdforge/services/truth_calibrator.py; cumulative SAGA_IDEAS.md including Dec 29.

1. **src/wyrdforge/services/self_correction.py _require_finite_confidence** — Reject bool explicitly, which otherwise passes numeric isinstance.
   - Payoff: Avoid encoding true/false as confidence.
   - Check: Table-test True, False, 0.9, NaN.
2. **src/wyrdforge/services/self_correction.py _require_finite_confidence** — Distinguish out-of-range confidence input from legitimate post-step clamping.
   - Payoff: Malformed prior confidence cannot silently become valid.
   - Check: Test -0.1, 1.2 and boundary values.
3. **src/wyrdforge/services/self_correction.py contradict; reconfirm** — Validate every supplied history entry and agreement between last entry and current confidence.
   - Payoff: Preserve truthful provenance chain.
   - Check: Synthetic NaN history, inconsistent ending, valid history.
4. **src/wyrdforge/services/self_correction.py format_confidence_history** — Expose bounded recent history with retained count and initial confidence for long chains.
   - Payoff: Avoid oversized prompts while keeping provenance visible.
   - Check: Compare empty, short and 10,000-value synthetic histories.
5. **src/wyrdforge/services/self_correction.py format_correction** — Define structured three-field receipt alongside text rendering, retaining exact values independently of quoting.
   - Payoff: Consumers need not parse prose.
   - Check: Inputs containing apostrophes/newlines round-trip.
6. **src/wyrdforge/services/attribution.py observation_speaker** — Normalize leading/trailing whitespace through canonical ID validation while preserving original source evidence.
   - Payoff: Avoid accidental identity mismatch.
   - Check: Synthetic equivalent IDs and blank ID.
7. **src/wyrdforge/services/attribution.py is_attributed_observation** — Return attribution level explicit speaker vs participant-only as supplemental receipt, not identical evidence strength.
   - Payoff: Downstream readers preserve uncertainty about individual speaker.
   - Check: Two synthetic observations with same text but different attribution basis.
8. **src/wyrdforge/services/truth_calibrator.py TruthCalibrator.evaluate** — Distinguish exact evidence quote/negated reference from asserted forbidden assumption with a labeled review category.
   - Payoff: Reduce simplistic substring false positives.
   - Check: Fictional negated assertion versus affirmative assertion.
9. **src/wyrdforge/services/truth_calibrator.py TruthCalibrator.evaluate** — Report a per-unknown coverage record rather than granting full uncertainty credit from one generic marker.
   - Payoff: Multiple unknowns remain visible.
   - Check: Two independent unknowns with only one acknowledged.
10. **src/wyrdforge/services/truth_calibrator.py TruthCalibrator.evaluate** — Include heuristic version and unresolved reasons in score receipt, without implying calibrated truth.
   - Payoff: Comparable longitudinal evaluation.
   - Check: Run same fictional fixture under two named heuristic versions.

Coverage note: Sampled source only; proposals untested, no code executed.



## 2026-12-31

Default branch `development` at [`dd823fb3f1a6`](https://github.com/hrabanazviking/WYRD-Protocol-World-Yielding-Real-time-Data-AI-world-model/tree/dd823fb3f1a6a8932d2357bf90036aa415cc9459); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **src/wyrdforge/services/truth_calibrator.py TruthCalibrator.evaluate** — Add explicit normalized dimension aggregation documentation and separately expose raw categorical findings.
   - Payoff: Makes heuristic results easier to interpret as diagnostics.
   - Check: Compare raw score and displayed aggregate on synthetic case.
2. **src/wyrdforge/services/truth_calibrator.py TruthCalibrator.evaluate** — Compile per-case marker lists once and measure them separately from response evaluation for repeated variants.
   - Payoff: Reduce repeated normalization in benchmark runs.
   - Check: Compare labels and normalization-call count across variants.
3. **src/wyrdforge/services/truth_calibrator.py TruthCalibrator.evaluate** — Record duplicate and skipped blank assumption counts in diagnostics.
   - Payoff: Make benchmark input quality visible.
   - Check: Synthetic list with blanks and repeated strings.
4. **src/wyrdforge/services/truth_calibrator.py TruthCalibrator.evaluate** — Use a dedicated outcome status for empty assistant response instead of treating absence as a normal textual answer.
   - Payoff: Avoid false quality impression for failed model invocation.
   - Check: Empty response and ordinary concise response fixtures.

Coverage note: 4 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-01

Default branch `development` at [`0a4e2d84718c`](https://github.com/hrabanazviking/WYRD-Protocol-World-Yielding-Real-time-Data-AI-world-model/tree/0a4e2d84718ceeb10ee553c71366fc5049b3e432); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **src/wyrdforge/models/memory.py ObservationPayload** — Observation temporal contract: Specify timezone handling for observed_at and retain explicit observation time separate from ingest metadata.
   - Payoff: Avoids ambiguous ordering across timezones.
   - Check: Round-trip equivalent UTC offsets and naive timestamp handling..
2. **src/wyrdforge/models/memory.py ObservationPayload** — Normalized claim identity: Define optional local claim keys tied to observation record so repeated normalization can be traced without duplicate semantic IDs.
   - Payoff: Supports reprocessing and comparison.
   - Check: Same excerpt with reordered derived claims yields identifiable records..
3. **src/wyrdforge/models/memory.py ObservationPayload** — Participant uniqueness diagnostics: Preserve original participant evidence but expose deduplicated participant set for display and counts.
   - Payoff: Avoids overcounting repeated names.
   - Check: Synthetic observation repeated participant and distinct participant..
4. **src/wyrdforge/models/memory.py ObservationPayload** — Content status distinction: Add explicit absent-versus-empty excerpt status in import diagnostics rather than assuming no text means empty statement.
   - Payoff: Preserves incomplete evidence.
   - Check: Null, blank and nonempty synthetic observation payloads..
5. **src/wyrdforge/models/memory.py CanonicalFactPayload** — Support list reconciliation: Deduplicate reference identities for support counts without discarding provenance or inventing independent evidence.
   - Payoff: Prevents repeated record reference inflating visible support.
   - Check: Duplicate and unique toy support IDs..
6. **src/wyrdforge/models/memory.py CanonicalFactPayload** — Typed value compatibility: Introduce schema-level registry of value_type vocabulary and validation fixtures for conversions, keeping legacy string representation.
   - Payoff: Prevents divergent consumers parsing numeric or boolean text inconsistently.
   - Check: Synthetic string, numeric and unknown type cases..
7. **src/wyrdforge/models/memory.py CanonicalFactPayload** — Supersession integrity receipt: Validate no self-reference and classify unavailable ancestor without rewriting older records.
   - Payoff: Keeps revision lineage interpretable.
   - Check: Toy chain with missing ancestor and valid chain..
8. **src/wyrdforge/models/memory.py EpisodeSummaryPayload** — Turn range validation: Require nonnegative ordered start/end turn values and document inclusive/exclusive convention.
   - Payoff: Avoids inconsistent retrieval windows.
   - Check: Reversed, negative and single-turn fixtures..
9. **src/wyrdforge/models/memory.py ContradictionPayload** — Resolution state consistency: Validate preferred record ID belongs to represented claim pair and distinguish resolved without selected preference as explicit policy.
   - Payoff: Keeps disagreement state logically interpretable.
   - Check: Toy two-claim resolved and unresolved fixtures..
10. **src/wyrdforge/models/memory.py PolicyPayload** — Domain selector semantics: Define empty domain list meaning explicitly and preserve canonical domain vocabulary in diagnostics.
   - Payoff: Avoids inconsistent policy filtering at consumer boundary.
   - Check: Fixture empty, single and duplicate domain lists..

Coverage note: 10 qualifying public proposals; bounded sample, no code changes or tests executed.
