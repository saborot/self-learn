# Current status

_Last updated: 2026-11-21. Checked against the ChatGPT projects on Nov 21; no new study logged yet._

| Track | Confirmed progress | Resume at |
|---|---|---|
| Product Engineering (24 wk, Nov 23 2026 to May 9 2027) | 0/24 weeks (Week 1 in progress). **Output vs outcome vs impact: done Nov 21** (U-001). **Four product risks + CSV-export exercise: done Nov 23** (W01-Mon); explain-back passed, CSV reply reviewed. Habit to build: name the riskiest assumption + the cheapest non-code test unprompted. | Tue: evidence-based skills baseline across the 6 roadmap capabilities |
| AWS 90-day guide | Weeks 1–7 done; Week 8 Days 1–3 done. **Week 8 Day 3, cost vs reliability: done Nov 25** (W01-Wed): 4 questions answered, checkout vs internal tool trade-off table, explain-back passed. Lesson: the availability target must be paid for by the redundancy. | Week 8 Day 4: title not yet confirmed; ask him for the name from his checklist. |
| Cybersecurity 90-day | Weeks 1–6 done, including the Week 6 deliverables. Week 7 in progress. **Logs vs alerts: closed Nov 28** (U-002, ~30 min): pending question answered correctly; full chain log → rule → condition → notification → owner. **Signal vs noise (credential stuffing): mostly understood**; the building analogy in Taglish made it click. Detection spec v1 written and reviewed (`logs/cybersecurity/2026-11-28-logs-vs-alerts.md`). | Open with: per-IP rate limiting explained conceptually (why it only half works vs distributed IPs). Then revise the spec's rules (add a global / fail-then-success rule with severities) and first response (scope → contain → no blanket lockout). Then IOCs. |
| Robotics / mechatronics | 12-week mechatronics learning path **complete** (Apr 3, 2026). Obstacle-avoiding robot build (ChatGPT chat "Obstacle-Avoiding Robot Build"): sensor pipeline done Sep 26. TB6612 headers soldered Oct 4 and checked with a multimeter. Motor A and B tested Oct 6–13. Chassis assembled; drivetrain and movement layer complete. First combined FORWARD/TURN/STOP state-machine sketch written for a bench test with the wheels lifted. Oct 27: picked wire harness connectors and an Anker 5,000 mAh power bank for mounting. | Finish the bench test of the combined sketch, then mount the electronics and power, then the first floor run. Planned afterward: confirmation-reading rule for big sensor jumps, then wheel encoders / sound / voice / AI; "Pocket Vault" fingerprint project after the robot. |
| Leadership / communication (no slot; practiced inside real work) | No verified checkpoint. A ChatGPT project "Learning Leadership" exists but hasn't been reviewed. | First: a baseline reflection: one recent leadership or communication moment, what went well, and one thing to practice |
| Bloopo (Sat) | Submitted for app review; launch not confirmed | First Saturday: write a baseline checkpoint note |

Not reviewed: ChatGPT projects "Mechatronics" and "Animatronics", and earlier Cybersecurity chats (already summarized in the checkpoint). The 96-task PE tracker file in ChatGPT wouldn't open in preview.

## Week 1 (Nov 23–28) Product Engineering targets
Leave each one unchecked until there's evidence for it.
- [x] Outputs vs outcomes vs impact, explained back (Nov 21, U-001)
- [x] Four product risks (value, usability, feasibility, viability), explained back, plus the CSV-export exercise (Nov 23, W01-Mon)
- [ ] Evidence-based skills baseline across the 6 roadmap capabilities
- [ ] Two reachable B2B customer groups named
- [ ] One-page product engineering manifesto

## Open items (settle them when they come up; don't ask about them up front)
- Wed/Fri rotation: the ledger uses AWS, then Cyber, then Robotics, repeating. This is a proposal and hasn't been confirmed.
- AWS and Cyber: no study since Oct 1 / Oct 9 according to ChatGPT. Ask only if he studied somewhere else.
- The 96-task PE tracker is in ChatGPT (Library / Learn Product Engineer / Product_Engineer_24_Week_Study_Tracker.md). It wouldn't preview, and downloading it needs his OK.
- Capstone customer segment.
- Week 1 conflicts: Thu Nov 26 is Thanksgiving and Fri Nov 27 is the day after.
