# Smart Traffic | Traffic operations and incident investigation

**Proposal • Baseline 194ca37 • [Engineering plan](ENGINEERING_PLAN.md)**

A junction dashboard shows a sudden drop in vehicle counts. Did traffic clear, did a vehicle block a lane, or did a camera stop sending data? Give an operator enough evidence to decide, act and verify recovery.

Start with one junction, two approaches and a replayable incident. Citywide operations are the long-term direction. Every capability below is planned unless explicitly described as existing.

## The first two weeks

| Time | Build | Exit test |
| --- | --- | --- |
| Days 1–3 | Record a normal interval and an obstructed interval as synthetic track events. Create a second fixture with a feed outage. | Replaying each fixture twice gives identical counts and incident IDs |
| Days 4–6 | Display two approaches, visible coverage, throughput, queue estimate and event timeline | A missing feed renders unknown rather than zero vehicles |
| Days 7–9 | Open an incident with baseline comparison, camera health and linked observations | The operator can distinguish missing telemetry from congestion |
| Days 10–12 | Add a read-only investigation assistant with a deterministic fallback | Every claim links to evidence. Missing evidence produces an explicit uncertainty |
| Days 13–14 | Record a three-minute demo and observe two independent reviewers using it | Reviewers identify the affected approach, likely cause and next check without coaching |

Use existing detections or synthetic events. Learning custom model training is optional for this milestone. Ask operators, campus transport managers or parking supervisors which recurring decision this would help them make. Continue if at least one can supply a realistic scenario and the replay improves their investigation. Otherwise retain the replay engine as a smaller portfolio project.

## Workspaces

| Area | Main decision | Functions |
| --- | --- | --- |
| Command center | Where should I look first? | Map and list views, zone filters, feed freshness, open incidents, queue estimates, shift handover |
| Live view | What is happening now? | Camera selector, tracking overlays, line counts, focused region, pause, capture and calibration status |
| Camera fleet | Can I trust this feed? | Registration, orientation, heartbeat, disconnect history, clock drift, frame quality and calibration expiry |
| Traffic analytics | How does this interval compare? | Time-of-day baselines, class mix, direction, throughput, queue duration, peak periods and exports |
| Incident desk | Who is handling this? | Triage, assignment, acknowledgement, escalation, evidence, comments, resolution and reopening |
| Review desk | Is a potential violation supported? | Restricted evidence, duplicate checks, measurement validity, reviewer reasons, rejection and appeal |
| Planning | Which change is worth testing? | Historical comparisons, forecast intervals, simulated signal plans and scenario reports |
| Administration | Who may access what? | Organizations, zones, roles, retention, export approvals and audit history |

### Live view design

Give the video most of the screen. Keep camera selection, start or pause, capture and status visible. Put counts and current alerts on the right and a scrubber below. On mobile, use a full-width player with one expandable panel. Support keyboard navigation, text labels and cues beyond color.

- **Monitor** shows tracking, counts and health by default.
- **Analyze** adds direction lines, heatmaps, speed estimates, queues and historical comparisons.
- **Configure** owns regions, calibration, model settings and diagnostics. Save versioned profiles per camera.
- **Review** opens the exact time range and linked evidence without restarting the live feed.

Preserve existing batch and uploaded-video tools as a replay workspace. Keep voice controls optional. Display source frame rate and inference rate separately.

## Capability roadmap

### 1. Trustworthy observations

Count directional crossings once per track and line. Surface unstable identities, dropped frames and coverage gaps. Estimate speed only on a validated road plane with reliable timestamps. Recognize posted speed signs as candidates for review. Maintain approved limits separately with location, direction, effective period and provenance. Never infer a binding limit from one image.

### 2. Incident operations

Start with stationary vehicles, blocked lanes and feed loss. Add wrong-way travel, unusual queues, potential collisions and road hazards after collecting representative examples. Correlate nearby observations by time and geography. Let operators merge duplicates, reject false alerts and mark recovery. Keep the original observations intact.

### 3. Analytics and planning

Compare equivalent weekday and time windows with sufficient coverage. Show counts, confidence and missing intervals. Queue length needs a visible stop line and lane geometry. Signal measures such as arrivals on green require synchronized phase data. Compare candidate timing plans in simulation before presenting recommendations. See the [FHWA signal performance guide](https://ops.fhwa.dot.gov/publications/fhwahop20002/fhwahop20002.pdf).

### 4. AI investigation

An operator asks why the east approach slowed. Retrieve same-period baselines, feed health, counts, incidents and permitted clips. Return observations, competing explanations, uncertainty and the next useful check. If the adjacent camera is offline, state what cannot be corroborated. Offer a shift report with links to the underlying intervals. Operators retain assignment and closure authority.

### 5. Review and administration sandbox

Use synthetic identifiers only. A potential event proceeds through evidence validation, duplicate screening, human review, approval or rejection, simulated notice, dispute or sandbox payment, receipt and closure. A disputed case pauses collection. Preserve reviewer identity, reason, calibration revision and the evidence seen at decision time. Route missing information to review, never automatic punishment.

Defer public-road enforcement, real owner lookup, real fines and live signal control. A demonstration cannot establish legal authority or measurement certification. Restrict raw footage, blur identifying details in exports and keep a documented deletion schedule.

## Success criteria

Publish one normal replay, one obstruction, one outage and one ambiguous case. Report counting error against manual labels, false alerts per camera-hour, incident detection delay, operator time to explanation and unsupported AI claims. Separate simulated events per second from measured video frames per second. A polished demo includes failure and recovery, with the assistant switched off for one run.
