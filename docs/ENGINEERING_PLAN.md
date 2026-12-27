# Smart Traffic | From one browser loop to replayable operations

[Product plan](PRODUCT_PLAN.md) · Engineering proposal against 194ca37

## Fix correctness before scaling

| Existing path | Observed behavior | Change and regression test |
| --- | --- | --- |
| [Live detection](../frontend/src/LiveDetection.js) | The frame counter advances only with traffic signs enabled. Other modules test it modulo 30 | Use independent elapsed-time schedules. With signs disabled, verify bounded OCR attempts and timeline updates |
| [Live detection](../frontend/src/LiveDetection.js) | The five-second save effect depends on changing track arrays | Read the latest snapshot from a stable interval. Run a fake clock for 15 seconds under continuous updates |
| [Live detection](../frontend/src/LiveDetection.js) | Heatmap and timeline flags can be stale inside the callback | Supply a current configuration snapshot. Toggle both during inference and check for duplicate loops |
| [Live detection](../frontend/src/LiveDetection.js) | Region filtering happens after full-frame detection | Compare cropping with full-frame inference. Remap coordinates and test objects on region boundaries |
| [Dashboard](../frontend/src/Dashboard.js) | Browser statistics and generated examples share storage | Separate simulations by run ID. Connect authenticated history to the [detection API](../backend/routes/detection.py) |
| [Deep Scan](../backend/main.py) | Browser uses a local endpoint and the server makes a blocking provider call | Centralize API configuration, bound concurrency, set deadlines and return a visible unavailable state |

Stop media tracks and invalidate outstanding inference when navigating away. Test rapid camera switching and late responses. Reuse [tracking](../frontend/src/utils/SimpleTracker.js), [calibration](../frontend/src/utils/PerspectiveCalibrator.js) and [speed estimation](../frontend/src/utils/SpeedEstimator.js) behind adapters. Check time units, perspective and known-distance tracks before displaying speed.

## Architecture and deployment boundaries

Keep React and FastAPI for the first release. Migrate touched UI features to TypeScript incrementally. Keep the existing login and history endpoints behind adapters. Avoid a second web framework while the product is being validated.

```mermaid
flowchart LR
    A[Replay or camera] --> B[Track adapter]
    B --> C[Validated observations]
    C --> D[Windowed counts and health]
    D --> E[Incident rules]
    E --> F[Operations API]
    D --> F
    F --> G[Operator console]
    F --> H[Read-only investigation tools]
    H --> I[Evidence-linked report]
```

| Proposed module | Sole responsibility |
| --- | --- |
| fleet | Camera identity, zone geometry, credentials references, calibration and configuration history |
| ingestion | Validate schema, timestamps, source sequence and deduplication |
| vision | Frame sampling, detection, tracking and optional OCR with bounded queues |
| analytics | Event-time windows, coverage, baselines, forecasts and late corrections |
| incidents | Rules, state transitions, assignment, escalation and resolution |
| evidence | Clip references, access control, redaction, retention and audit |
| investigations | Authorized tool calls, evidence references, model budgets and evaluation |
| review | Separate sandbox cases, human approvals, appeals and simulated receipts |

Start with the UI, API and one worker under Compose. Use PostgreSQL with PostGIS for new geographic and operational records when persistence is needed. Keep existing history readable through an adapter. Use object storage for permitted clips. Introduce a broker only when replay, burst handling or independent consumers demand it. Partition by camera and preserve ordering within a source session.

## Observation contract

Illustrative fixture with no personal identifiers. Coordinates are normalized to the source image.

```json
{
  "schema_version": 1,
  "event_id": "run17-east-session2-0412",
  "run_id": "run17",
  "source_kind": "simulation",
  "camera_id": "east",
  "session_id": "session2",
  "sequence": 412,
  "observed_at": "2026-01-15T08:01:02.400Z",
  "kind": "line_crossed",
  "track_id": "t27",
  "vehicle_class": "bus",
  "line_id": "east-entry",
  "direction": "inbound",
  "confidence": 0.94,
  "calibration_revision": "east-v3",
  "detector_revision": "fixture-v1",
  "position": [0.42, 0.71]
}
```

Validate the camera against the authenticated tenant. Deduplicate on run, camera, session and sequence. Track IDs expire with the session. Store arrival time separately. A crossing is emitted once per direction after a stable transition across the line. Mark late revisions and keep both original and corrected aggregates. A heartbeat with no vehicles differs from a missing heartbeat.

## Operator and agent interfaces

- **POST /replays** accepts a fixture revision, seed and playback rate. Return a run ID. Pause, resume and seek from checkpoints without duplicate events.
- **GET /intersections/{id}/windows** returns bucket boundaries, counts, coverage and revisions. Fill unavailable buckets with null.
- **GET /incidents/{id}/evidence** returns authorized metadata and expiring clip access. Log exports and access decisions.
- **POST /incidents/{id}/transitions** requires an expected version, actor, reason and idempotency key. Reject stale edits.
- **POST /investigations** accepts an incident ID and question. Expose only scoped tools for health, time windows, baselines and evidence. Return claims with evidence IDs, contradictory observations, gaps and recommended checks.

Treat scene text and uploaded descriptions as untrusted input. Tools validate scope outside the model. Reject invalid evidence references. Restrict inference time, calls and spend. When a model fails, show the underlying timeline and rule results. The assistant has no ability to authorize a notice, operate signals or change evidence.

## Performance and failure tests

| Scenario | Observable result |
| --- | --- |
| Replay the same stream twice | Same event totals and incident identities within a run |
| Camera restarts and sequence resets | New session accepted, previous tracks closed |
| Inference falls behind | Bounded memory, stale frames dropped with counters, operator warning |
| Clock drift or missing calibration | Withhold affected speed and cross-camera conclusions |
| Missing heartbeat during rush hour | Coverage gap and device incident, no artificial drop in demand |
| Model invents a cause or requests an unauthorized clip | Validation blocks unsupported claims and access |
| Worker crashes after writing an event | Retry produces one effective observation and one notification |

Measure source FPS, processed FPS, dropped frames, queue age, p95 event delay, memory and reconnect time per camera. Use manual crossing labels and calibrated reference tracks. Stratify results by lighting, occlusion and vehicle class. Compare a simple same-weekday forecast against any learned model on later unseen dates.

## Delivery sequence

1. **Replay and tests.** Commit fixtures, expected counts, a controllable clock and regression tests for the existing loop.
2. **Console.** Split the view into camera lifecycle, scheduler, canvas renderer, metrics and configuration. Permit one in-flight inference per stream. Render UI summaries at a lower cadence than overlays.
3. **Incidents.** Add window aggregates, assignment, evidence review, recovery and an audit log. Show identical results with the AI provider unavailable.
4. **Investigation.** Add typed tools, a read-only workflow and cases for obstructed, offline, normal and ambiguous feeds. Score evidence validity and correct abstention.
5. **Pilot scale.** Benchmark one real stream, then multiple streams on named hardware. Generate separate virtual device load. Use [SUMO simulations](https://sumo.dlr.de/userdoc/Tutorials/index.html) for repeatable traffic scenarios.
6. **Operations.** Add dashboards, alert thresholds, retention jobs, backup restoration tests and a rollback exercise. Consider Kubernetes or analytical storage only after documenting the bottleneck.
