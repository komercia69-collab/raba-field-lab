---
layout: page
title: "RABA Field Lab"
permalink: /
raba_status: "non-canonical"
---

# RABA Field Lab

**An AI system can keep executing a human decision after the facts that decision was based on have changed.**

Everything still works. Every check is green. But the reason for the action is gone, and no one was asked again.

RABA Field Lab is an independent research space that examines this gap at the boundary between human decisions, AI systems, and real-world action.

---

## A simple example

A person approves an automated process under certain conditions: a date, a map, a known state of the plant.

Later one of those conditions changes, for example a repair starts next to the line. No system records it as an event, so the system cannot see the change directly.

- The equipment is healthy.
- All parameters are within limits.
- The AI acts within its original permission.

Safety systems protect against **unsafe execution**. The open question here is different:

> **How can a system notice that the basis of a human approval may no longer hold, and return the decision to the human, without deciding in their place?**

For any condition behind an approval, there are three states, not two:

- **confirmed**: the condition is known to still hold;
- **changed**: the condition is known to have changed;
- **unknown**: its current state cannot be confirmed.

An unknown state is not automatically the same as "no change" or "safe to proceed".

*Illustrative example, not a live-system case.*

---

## Current research question

**A human approval rests on conditions. When a material condition changes, or can no longer be confirmed, the approval may need to return to the human.**

Not every change matters. Part of the research is telling material changes apart from noise.

| Physical safety asks | This research asks |
|---|---|
| Can the action be executed safely? | Is the action still justified? |
| Are physical limits exceeded? | Do the original premises still hold? |
| Should execution change? | Should the decision be reconsidered? |

Adjacent work already exists: intention reconsideration, goal-driven autonomy, execution monitoring, and continuous authorization for AI agents. I compare against these before claiming anything new.

**Status:** open research hypothesis. Novelty and the need for a separate mechanism are not established.

**Course:** `CONTINUE / PRESSURE-TEST`

Three distinctions this work keeps separate:

- an observation is not a determination of materiality;
- technical capability is not authority;
- authority to suspend execution is not authority to change the human decision.

The earlier research trail, from meaning preservation to governing relationships, is kept in the [research note]({{ "/meaning-preservation-in-ai-transformation.html" | relative_url }}) and the [research area](https://github.com/komercia69-collab/raba-field-lab/tree/main/research).

---

## Physical test bench

A small learning robot with an independent guard: the agent drives, and the guard does not simply trust it.

| This bench shows | Next research step |
|---|---|
| **Execution safety:** can the robot keep moving within safe physical limits? | **Execution basis:** do the conditions under which a human allowed the task still hold? |

The current bench is a step toward the second question, not a validation of it.

*Home experiment, not a product or validation.*

<video controls muted playsinline preload="metadata" width="100%" poster="{{ '/assets/robot-guard-poster.jpg' | relative_url }}">
  <source src="{{ '/assets/robot-guard.mp4' | relative_url }}" type="video/mp4">
  Your browser cannot play this video. <a href="{{ '/assets/robot-guard.mp4' | relative_url }}">Download it (MP4, 0.8 MB)</a>.
</video>

*Animated explanation, 36 seconds, no sound.*

[Full article](https://oleksandrshuliak.substack.com/p/fast-or-safe-why-a-learning-robot)

---

## How I work

`Question → Existing solutions → Strongest counterexample → Evidence → Residual problem → Decision`

Possible decisions: `CONTINUE / MODIFY / REUSE / REASSESS / STOP`

A valid result can be: **"The existing solution is strong enough. Do not build another mechanism."**

---

## Three investigations

### 1. External instructions → AI agent action — `REUSE / STOP`

**Tested:** whether external instructions to an AI agent (such as `llms.txt`) require a new governance mechanism.  
**Found:** existing controls (provenance, trust boundaries, authorization, sandboxing, audit, human approval) already cover the tested scenario.  
**Result:** no material residual found. No new mechanism built.

[Read the worked example](https://github.com/komercia69-collab/raba-field-lab/blob/main/research/residual-problem-test-llms-txt-worked-example.md)

### 2. Meaning preservation across AI transformation — `CONTINUE`

**Tested:** whether information can stay traceable while losing meaning that later matters for a human decision.  
**Found:** preserving data is not the same as preserving decision-relevant meaning.  
[Read the research note]({{ "/meaning-preservation-in-ai-transformation.html" | relative_url }})

### 3. Multi-agent meaning drift — `RESEARCH CASE`

**Tested:** whether agents can each follow local rules while the overall meaning drifts.  
**Found:** local compliance does not prove end-to-end meaning was preserved.  
*Synthetic worked example, not a live-system validation.*

[Read the worked case]({{ "/multi-agent-meaning-drift-worked-case.html" | relative_url }})

---

## Why negative results count

Sometimes the best outcome is showing that a problem is already solved well enough. That avoids duplicate mechanisms and keeps effort on boundaries that are genuinely open.

**Sometimes the best new mechanism is the one research shows we do not need to build.**

---

## Methods & sources

The main method is the **Residual Problem Test**: if existing solutions work in their strongest reasonable form, what material problem still remains?

[Residual Problem Test](https://github.com/komercia69-collab/raba-field-lab/blob/main/research/residual-problem-test.md) · [Research](https://github.com/komercia69-collab/raba-field-lab/tree/main/research) · [Cases](https://github.com/komercia69-collab/raba-field-lab/tree/main/cases) · [Templates](https://github.com/komercia69-collab/raba-field-lab/tree/main/templates)

---

## Research contact

Relevant prior work, counterexamples, and bounded research questions are welcome.

[LinkedIn](https://www.linkedin.com/in/oleksandr-shuliak-49039285/) · [Email](https://mail.google.com/mail/?view=cm&fs=1&to=raba.fieldlab@gmail.com) · `raba.fieldlab@gmail.com`

---

## Boundaries and transparency

This is a non-canonical public research space. Publication here does not mean canon, validation, adoption, endorsement, partnership, certification, compliance, or commercial readiness. Contact implies no employment, partnership, validation, or adoption. Some material is based on public research and synthetic examples; such cases are labelled.

**Field Lab can challenge RABA. Field Lab cannot modify RABA.**

All research direction, publication, and status decisions remain with the Human Owner. AI assistants (ChatGPT; Claude) support research, comparison, structuring, and editing. AI-assisted analysis is not approval, validation, or canonicalization. Final responsibility for public content remains with the Human Owner.

[Field Lab governance boundary](https://github.com/komercia69-collab/raba-field-lab/blob/main/GOVERNANCE.md)
