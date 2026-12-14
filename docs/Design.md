# How a ride works

**Key decision:** a camera track is a guess about location. A ticket is a record of travel. Losing one must never cancel or transfer the other.

## One phone first

Mount the phone high at a diagonal facing the door and aisle. Mark a boarding line, reader area, seats and exit. Compare against eye level. During the demo the fixed phone replaces CCTV; inspect its screen between runs. It cannot also be a handheld camera elsewhere. A field version needs an authorised fixed feed or separate camera and a private handheld view.

```text
Camera → person boxes → short-lived tracks → door / aisle / seat events
                                                 ↓
QR validation or paper issue → candidate riders → confirm, change or defer
                                                 ↓
Stop sequence + exit evidence → private conductor review → clear trip data
```

## Walkthrough: rider A7, stop A to C

1. **Board.** Create A7 on inward crossing, not when someone stands up. Exclude the conductor selected during setup. Use direction and door state to reject double counts.
2. **QR route.** Rider chooses origin and destination, pays online and presents the code to a pole reader. Match a validated, unused scan to a rider in the reader zone at that time. A screenshot or a camera seeing a QR shape is not payment. Simulate validation for now.
3. **Cash route.** A paper sale remains available without a phone or network. Start with a conductor tap to select the recipient. Later suggest nearby tracks using issue time, hand approach and separation. Test printing delays. Returning change, passing a bag or a handshake alone cannot create a ticket.
4. **Resolve ambiguity.** For two plausible recipients, a hidden handover or no candidate, hold the transaction unassigned. Offer Confirm / Change / Later. For groups, select the covered riders and respect the paid count. Never infer a group solely from proximity. Keep manual checks available for passes and exceptions.
5. **Behind a crowd.** Retain A7’s record. Compare last position, elapsed time, movement and visible clothing regions. A seated rider hidden in the aisle is not an exit. Similar shirts or conflicting evidence mean yellow, not a guessed reassignment. No permanent visual profile.
6. **At C.** Use route order and a confirmed departure, not one noisy GPS point. An outward crossing ends tracking. If still clearly aboard, ask privately. If GPS or visibility is poor, defer. On confirmation of exit or end of run clear temporary records.

## Shared example inputs (synthetic, not BMTC formats)

```text
10:32:10  board   track=A7  door=rear  stop=A
10:32:14  issue   event=T19  mode=paper  from=A  to=C  count=1
10:32:15  suggest event=T19  candidates=A7,B2
10:32:18  confirm event=T19  track=A7
10:48:00  exit    track=A7  stop=C
```

Use one clock per run. Deduplicate event IDs. An operator correction replaces the previous link, not the sale. Keep identity confidence separate from fare status. A replay of T19 must not issue another ticket.

## What to benchmark, not promises

- Android/Kotlin + CameraX. Start with a person-only filter on EfficientDet-Lite0 INT8. Compare SSD MobileNet V2 or a small YOLO model via NCNN if needed. Check model licences and Android compatibility before shipping. Do not use a five-object tracker for a ten-person test.
- Try ByteTrack for frame-to-frame association. Motion prediction (Kalman filter) helps bridge short gaps. Consider lightweight OSNet appearance matching only if it improves held-out trials enough to justify heat, privacy and battery costs. No LLM required.
- Offline goal: vision and review in airplane mode with bundled models and synthetic events. Online purchase, real QR validation, reader hardware, ticket-machine access and CCTV integration are separate dependencies.
- Volunteers only, with consent and an opt-out. No faces used for recognition, no saved video by default, no cross-trip matching. Keep temporary features in memory. Store only anonymous trial counts. Obtain permissions and a privacy review before any public pilot.

## Research reading order

1. [ByteTrack](https://arxiv.org/abs/2110.06864): use weaker detections to bridge partial obstruction. This cannot recover an invisible rider with certainty.
2. [TransitReID](https://arxiv.org/abs/2504.11500): compare visible body regions and trip-specific candidates. Its 88.3% first-choice result is on its own dataset, not our phone or a ticket-matching score.
3. [PMOF](https://arxiv.org/abs/2606.13910): overhead views in moving vehicles. Test placement before adding a larger model.
4. [Android object detection](https://ai.google.dev/edge/mediapipe/solutions/vision/object_detector/android): implementation starting point. Measure end-to-end speed, not published detector latency alone.

Other leads from discussion: T-Gated (bus geometry), H2O and HOH (object handovers). Verify the exact papers, dataset terms and relevance to small paper slips before relying on them. No claim of a ready-made BMTC model or worldwide uniqueness.
