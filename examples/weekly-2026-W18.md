---
tags: [weekly-review]
week: 2026-W18
range: 2026-04-27 / 2026-05-03
updated: 2026-05-04
---

# Week 2026-W18 Review

## 🎯 Wins
- Shipped vmagent NLB rollout to staging (5/3)
- Wrote up VictoriaMetrics remote-write protocol doc — 200+ views internally
- Closed V1PC-1019 (vmauth crash on config reload)

## 📚 Learnings
- VictoriaMetrics' `relabel_configs` run before `remote_write_relabel_configs` — affects how to drop metrics
- NLB target groups don't support cross-zone load balancing by default (gotcha vs ALB)
- Terragrunt's `--reset-then-reuse-values` is critical for preventing Helm values drift

## 📝 Notes written this week
- [VictoriaMetrics remote write](../../docs-vault/monitoring/victoriametrics-remote-write.md) — How rw protocol works (5/2)
- [vmagent operator](../entities/vmagent.md) — Internal notes on relabeling (5/1)
- [aws-nlb](../entities/aws-nlb.md) — NLB gotchas vs ALB (5/3)

## 🔄 Open loops
- [ ] (5d) Decide on Helm vs Operator for VictoriaMetrics — needs decision before next sprint
- [ ] (3d) V1PC-1024 vmagent ingestion rate anomaly in ap-northeast-1
- [ ] (8d) 🚨 Backfill alerts for new metrics — promote to project? Way bigger than I thought.

## ⏭️ Next week
- Decision: Helm vs Operator (8 days old, need to close)
- Start NLB rollout to prod (gated on staging stability over the weekend)
- Promote "alerts backfill" to a tracked project

## 🌱 Promotion candidates
The following are >7 days old in inbox/. Triage suggested:
- `inbox/2026-04-22-rust-async.md` (12d) → entities/rust-async.md? Looks like a clean reference note already.
- `inbox/2026-04-25-vpc-peering-ssl.md` (9d) → docs/aws/vpc-peering.md? Polished enough to publish.
- `inbox/2026-04-26-meeting-notes-platform-team.md` (8d) → archive (one-off meeting, no longer relevant)
