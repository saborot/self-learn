# Cybersecurity: Week 7, logs vs alerts, then signal vs noise

- **Date:** 2026-11-28 (Sat), ledger `U-002`. This took the Bloopo Saturday slot, which is blocked during app review. Planned `W01-Fri` (Nov 27) was rescheduled because of Thanksgiving. He studied in and out, and the session ran past the slot into the night.
- **Actual minutes:** ~30 (his estimate)
- **Status:** in progress. Logs vs alerts is closed. Signal vs noise is mostly understood. The detection spec is drafted and reviewed, and the revision is pending.

## Covered
1. **Logs vs alerts (closed).** Pending question: "100 failed logins on one account, nobody notified?" His answer: "logging but no alerting." *Correct.* He gave the reason when asked what turns logs into an alert: "metrics; an alert is triggered when a metric threshold is reached." *Feedback:* the core is right. Two gaps were re-taught. (a) Alerts can also be rules evaluated directly on log events (pattern or correlation), not only metrics. (b) An alert needs a destination and an owner. Full chain: log → rule/metric → condition → notification → someone who acts.
2. **Signal vs noise, using credential stuffing.** Attack path: breached credential list, 1–2 tries per account and per IP, spread across many IPs and hours, hidden inside the normal background of failed logins. Impact: account takeover, fraud, support cost. Defenses: MFA, breached-password checks, rate limits per IP and globally, bot challenge. Detections: global failure ratio compared with a baseline, failures on non-existent usernames, failure followed by success from a new device or IP.
3. **Analogy at his request** (an apartment building with per-door alarms vs a lobby CCTV guard), then **the same analogy in Taglish**. He said this is what made it click: "Especially when you use Taglish, it was easier for me."
4. Side question: is this worth learning now that AI exists? Answer: tool syntax matters less; judgment matters more (his first rule looked fine but missed stuffing). It also ties to PE (security as a viability/trust risk, B2B security reviews).

## Explain-back
- *Why does a per-account threshold miss stuffing?* He said: "attempts timed apart, different IPs." **Half right.** That explains why it beats per-IP and time-window rules. For per-account rules the reason is that each account gets only 1–2 tries: the attack goes wide across accounts, not deep on any one.
- *A rule that catches it, plus a false positive:* he said "baseline deviation; FP = a user mistyping." **The rule is right and the FP is wrong.** One user can't move a global rate. The real FPs are an auth bug or bad deploy, an IdP outage, a forced password reset, and traffic spikes. Tuning: use a ratio rather than a count, a seasonal baseline, correlation with non-existent usernames, and suppression during deploys.
- *In the analogy, what is per-IP rate limiting, and why does it only half work?* He said: "2 tries in 5 minutes." **Not yet.** He gave a threshold instead of the concept. Taught: it's the guard stopping each helper after a couple of tries. The attacker simply hires more helpers (more IPs), so it stops a lone attacker but not a distributed one. A tight per-IP limit also blocks real users behind shared IPs (office NAT, mobile carrier CGNAT).

## Artifact: detection spec (draft v1, his)
> Log username, time, and request IP. Alert if login failed 3 times on the same account within 5 minutes. Admin gets notified, severity medium. FP: a user who temporarily forgot their password. Sending a confirmation to the user when they try to log in would reduce FPs. First response: lock the account.

**Review feedback:**
1. Main gap: the rule can't catch credential stuffing. Add a global rule (failure ratio > 3× the same-hour-last-week baseline for 10 min, or > N failures on non-existent usernames).
2. 3 failures in 5 min is very noisy. Raise it to 10+, or use failure followed by success from a new IP or device.
3. Set severity per rule: a single account is low (log or ticket). Stuffing, or failure followed by success, is high and pages on-call auth/security. Name a role, not "admin".
4. Fields: add the outcome and failure reason (bad password / no such user / MFA failed), user-agent or device ID, geo/ASN, request ID. Never log the submitted password.
5. The "was this you?" confirmation is a defense, not tuning. Tuning changes the rule: thresholds, allowlists, deploy suppression, seasonal baselines.
6. Locking the account first is risky: an attacker can lock users out, and a stuffing run would lock thousands. Better first 10 minutes: scope it (one account or many, any successes?), contain successful logins (revoke sessions, force reset), contain the source (rate-limit or challenge the IP/ASN/UA). Lockout only as a temporary per-account measure with self-service unlock.

## Next step
Open the next Cyber lesson with:
1. The per-IP rate-limit question, answered conceptually: what it is in the building analogy, and why it only half works.
2. Revise the spec: rewrite **the rules** (keep the per-account rule, add the global or failure-then-success rule with thresholds and severities) and **the first response**. Then mark the artifact done.
3. Then move on to IOCs.

Coaching note: explain new concepts with an everyday analogy, and offer Taglish. It worked well this session.
