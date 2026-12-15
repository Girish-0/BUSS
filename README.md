![BusPass · Bengaluru — Can a bus remember who paid without remembering faces? A blue city bus on ticket T19.](Visuals/Ticket.png)

**You’re the conductor.** Two riders board together. You hand ticket **T19** to one of them. Someone squeezes past with a bag. By the time you’ve counted out the change, the riders have switched places.

One still needs a ticket. **Which one?**

<details>
<summary><strong>Open the conductor’s view · 10:32:15</strong></summary>

#### T19 · Paper ticket · Stop A → C

| What the phone saw | What it knows |
| --- | --- |
| `10:32:14` A ticket was issued | One fare paid |
| `10:32:15` Two hands reached across the aisle | Either A7 or B2 could have taken it |

**There isn’t enough information to choose.** The phone should ask you. If you remember handing the ticket to A7, confirm it. Only B2 stays on your list. If you’re unsure, leave T19 unassigned until you can check privately.

*Illustrative replay with simulated events. [Follow T19 through the system →](docs/Design.md#shared-example-inputs-synthetic-not-bmtc-formats)*

</details>

## One ticket, two ways to pay

**BusPass is an Android concept for conductors on crowded Bengaluru buses.** The idea is to show a short, private list of riders who may still need help, instead of making everyone show a ticket again.

<p align="center">
  <img src="Visuals/01-Passenger.png" width="48%" alt="QR concept: a passenger scans at the door.">
  <img src="Visuals/02-Assisted.png" width="48%" alt="Cash concept: the conductor hands over a paper ticket.">
</p>

**With QR**, a scan gives the phone a time and a place to look. **With cash**, the phone compares the ticket’s issue time with the handover. The rider needs neither a smartphone nor a new way to pay.

[See the four illustrated scenes (PDF)](Visuals/BusPass.pdf) · [Read the original idea](Idea.txt)

## What happens when the camera loses you?

**Your ticket stays valid.** The camera can lose your position. It can’t undo a sale or silently move your ticket to somebody else.

In our design, a mounted phone tracks movement at the door. Video stays on the device. No facial recognition. Temporary IDs expire at the end of the trip. GPS identifies the stop; the camera watches for an exit.

<details>
<summary><strong>Explore the conductor’s four private labels</strong></summary>

| Label | Meaning | What to do |
|---|---|---|
| Red · Pending | A person boarded; no ticket linked yet | Allow time to scan or offer help |
| Green · Matched | A valid ticket is linked to this trip | No repeat check |
| Yellow · Unsure | The camera lost sight of someone or two matches are plausible | Preserve the ticket; confirm or correct the suggestion |
| Red · Check stop | Bus left the destination and the rider still appears aboard | Ask privately; a missed exit is possible |

Yellow is a refinement to the original storyboard. Show words as well as colours. No status proves fare evasion. Only the conductor sees the list, never the driver or other riders.

</details>

## How we’ll know if it helps

Our first five-day prototype will cover **the doorway only**. Ten volunteers will board three times with BusPass and three times without it. We’ll simulate paper and QR transactions, swap positions and deliberately block the camera.

| Question | Target for 30 boardings per condition |
| --- | --- |
| Did the phone pick the right rider before correction? | At least 27 of 30, counting deferrals as misses |
| Did anyone keep the wrong ticket after review? | Zero incorrect links |
| Did riders have to show a ticket again? | At least 25% fewer repeat checks than the manual run |

We’ll count extra taps and time spent boarding, too. If the manual run has no repeat checks, we’ll report counts rather than claim a percentage improvement.

**Current stage: experiment design.** These are targets, not results. The illustrations are mockups. There’s no Android build, live ticket feed or BMTC partnership yet.

[Technical design & research](docs/Design.md) · [12 test scenarios](docs/Trials.md) · [Blank observation sheet](Trials.csv)

<details>
<summary>For the team · first work session</summary>

[Original entry draft](docs/Entry.md)

| Owner | First deliverable | Ready when |
|---|---|---|
| Vision | Fixed Android camera, doorway line and temporary IDs | Two people cross paths; log any ID swap or loss |
| Tickets | Mock QR and paper events, confirm/change controls | One ticket cannot accidentally verify two unrelated riders |
| Field test & UI | Private review list, stop controls, independent observations | Reproduce a missed exit and correct it without losing the ticket |

**First integration:** run A → B → C with two volunteers. One scans for C, the other pays cash for B. Block the camera, swap seats, then leave at B. Compare the app’s decision with the observer’s notes. Fix incorrect matches before adding more passengers.

If tracking is unreliable, narrow the demo to matching riders at the door and asking for confirmation. Do not claim continuous tracking.

</details>
