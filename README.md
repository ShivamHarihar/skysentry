# SkySentry — Drone Security Monitoring Agent

A drone security monitoring agent for a docked drone watching a business park. It ingests a
frame-by-frame stream of scene descriptions plus drone telemetry, detects and tracks objects and
people across frames and zones, raises rule-based alerts with a recommended action, groups related
alerts into incidents, and indexes every frame so a whole flight can be searched by time, object,
zone or entity.

The video feed is **simulated**: each frame arrives as one line of text (what the camera sees) with
telemetry (battery, altitude, position). That keeps the agent reproducible and testable without a
drone or a video model, and it puts the interesting work where it belongs — parsing messy
descriptions, keeping identity across frames, and deciding what deserves an alert.

Live demo: https://shivamharihar.github.io/skysentry/

## What it demonstrates

- **Frame parsing** — free-text descriptions turned into structured detections: roles, synonyms,
  plurals, unknown objects, empty scenes.
- **Entity memory** — the same person or vehicle re-identified across frames and zones, with visit
  counts and staff-versus-unknown separation, so the security van is never flagged.
- **Rule engine** — eight rules (R1–R8) covering night intrusion, loitering, perimeter breach,
  tampering, repeat entry, night vehicles, low battery and a chained intrusion sequence. Every alert
  carries a severity, the frame that triggered it and a recommended action for the guard.
- **Incident grouping** — related alerts collapse into one incident: the same person climbing the
  fence and then trying the garage door is one incident, not two alerts.
- **Frame index** — SQLite index of every frame, searchable by time, object, zone or entity.
- **Evaluation** — detection, tracking and alert precision/recall against hand-labelled ground
  truth, a v1 baseline kept in `v1/` for comparison, plus robustness checks on paraphrased and
  ambiguous descriptions and sweeps over the tracking and loitering parameters.

## Stack

Python 3 (standard library only), SQLite for the frame index, a single-page HTML/CSS/JavaScript
dashboard, deployed on GitHub Pages. No LLM in the alert path: every alert is deterministic and
traceable to a rule and an evidence frame.

## Run

```
python3 agent.py            # runs the pipeline, writes data/agent_output.json
python3 test_agent.py       # 19 behaviour tests (or: python3 -m pytest -q)
python3 eval.py             # scores v1 (folder v1/) and v2 against groundtruth.py
```

Open `index.html` for the dashboard, or use the live demo link above.

## Pipeline

```
simulator (frame descriptions + telemetry)   scenario.py
    -> caption parser                        detect.py   (sentences, roles, synonyms, plurals)
    -> entity memory                         memory.py   (identity across frames and zones, visit counts)
    -> rule engine R1-R8                     rules.py    (per-track alerts, severity, recommendation)
    -> incidents + one-line summary          agent.py
    -> SQLite frame index                    index.py    (query by time / object / zone / entity)
evaluation                                   groundtruth.py + eval.py  (v1 baseline in v1/)
```

## Results (v2, produced by `eval.py`)

| Check | v1 | v2 |
|---|---|---|
| Detection precision / recall (35 labelled detections) | 0.97 / 0.91 | 1.00 / 1.00 |
| Tracking (44 frame-level detections, identities split / merged) | F1 0.82, 1 split, 4 merged | F1 1.00, 0 split, 0 merged |
| Entity identity resolved (7 tracked objects) | 3 / 7 | 7 / 7 |
| Alerts (7 expected) | 6 raised, 2 false | 7 raised, 0 false, all with a recommendation |
| Paraphrased / ambiguous descriptions parsed correctly (18) | 6 / 18 | 15 / 18 |

These numbers are measured on a 42-frame simulated scenario against labels I wrote by hand. They
show the pipeline behaves as designed on that scenario. They are not a claim about accuracy on real
drone footage.

## Design decisions

- **Simulated text feed instead of real video.** Reproducible, no GPU, and the failure modes that
  matter (a person described differently in two frames, an object with no matching noun) are still
  exercised.
- **Rules instead of an LLM for alerting.** A security alert has to be explainable and repeatable:
  each one names the rule, the frame and the evidence. The parser is the only place language is
  interpreted.
- **v1 kept in `v1/`.** The evaluation needs a real baseline, so the earlier version ships alongside
  the current one and `eval.py` scores both.
- **Parameter sweeps.** Loitering sighting count/window and track-continuity minutes are swept in
  `eval.py` so the chosen values are shown to be a trade-off, not a guess.

## Known limits

- Identity is carried by the description: if the same person is described in two frames in ways that
  share no noun or zone, they split into two tracks. The sweep in `eval.py` shows where that breaks.
- The scenario is a small business park with English, structured descriptions. Real footage would
  need a detector in front of the parser; the parser interface is where it would plug in.
- Ground truth is hand-written for this scenario, so the scores above measure behaviour on this
  scenario, not general accuracy.
