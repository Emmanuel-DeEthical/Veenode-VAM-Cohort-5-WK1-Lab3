# Week 1 · Lab 3: Follow an Incident from Alert to Recovery

Learner name: Afunanya Emmanuel Chukwuebuka
Date: 2026-12-20

## Construct the timeline

Evidence file and row ID: timeline.csv (T01–T05)
Observation: Monitoring detected failures at 9:00 (T01); INC-105 was opened and logs preserved at 9:05 (T02); isolation occurred at 9:12 (T03); operations restored the last working version at 9:25 (T04); verification and lessons learned occurred at 9:40 (T05).
Interpretation: The outage was contained and rolled back within 25 minutes, with restoration logged at 09:25 (T04).
Uncertainty: Restoration at 09:25 still requires independent post-restore verification before closing the incident.
Recommended action and owner: Confirm service health checks post-restore and archive the timeline (Operations / Incident lead).

- What incident identifier was opened?
  My answer and reasoning: INC-105. It links the timeline, evidence, and decisions to a single incident record.
- At what time was the last working version restored?
  My answer and reasoning: 09:25. Event T04 records restoration at 09:25 (matching zero-padded formatting used in handling records).

## Match roles to evidence

Evidence file and row ID: roles.csv (rows 2–5)
Observation: SOC analyst triages alerts and correlates telemetry; digital forensics analyst preserves and examines evidence; ethical hacker assesses weaknesses within scope; GRC analyst assesses risk and documents controls and accountability.
Interpretation: Distinct career functions prevent overlapping actions and clarify escalation paths.
Uncertainty: Exact on-call rotation assignments are outside the offline evidence pack.
Recommended action and owner: Route alert correlation to SOC and governance/risk sign-off to GRC (Security leadership).

- Which role triages alerts and correlates telemetry?
  My answer and reasoning: SOC analyst.
- Which role assesses risk and documents accountability?
  My answer and reasoning: GRC analyst.

## Preserve trustworthy evidence

Evidence file and row ID: handling.txt (EV-105)
Observation: portal.log was copied at 09:07 by analyst Ada with the original kept read-only; transferred at 09:15 from Ada to forensic analyst Ben for incident analysis.
Interpretation: Read-only preservation and documented handoffs maintain chain of custody and integrity.
Uncertainty: Cryptographic hash verification of the live transfer is outside this offline snapshot.
Recommended action and owner: Maintain custody logs for EV-105 through post-incident review (Ben / Forensics).

- What is the evidence identifier?
  My answer and reasoning: EV-105.
- Who received the evidence from Ada at 09:15?
  My answer and reasoning: Ben.

## State what you do and do not know

Evidence file and row ID: handling.txt (CHG-105 & attribution note)
Observation: Change ticket CHG-105 authorised isolation and rollback, not public scanning; cause remains under review.
Interpretation: Scope boundaries and epistemic restraint avoid unauthorized actions and premature blame.
Uncertainty: Root cause (malicious vs. operational) is not yet established by the evidence.
Recommended action and owner: Complete root-cause review under CHG-105 scope before attributing blame (Incident response / GRC).

- What change ticket authorised the rollback?
  My answer and reasoning: CHG-105.
- Does the evidence establish that an attacker caused the outage? Answer yes or no.
  My answer and reasoning: no. The cause is still under review and must not be attributed to an attacker.