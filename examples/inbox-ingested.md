---
source: https://docs.victoriametrics.com/relabeling/
author: VictoriaMetrics docs
published: 2025-09-01
ingested_via: /ingest
tags: [monitoring, victoriametrics, relabeling]
updated: 2026-05-06
---

# Relabeling in VictoriaMetrics

> Source: [Relabeling cookbook](https://docs.victoriametrics.com/relabeling/), VictoriaMetrics docs, 2025-09

## TL;DR
VictoriaMetrics relabeling is mostly Prometheus-compatible but adds `if` filters, multiple values in `source_labels`, and stage hints (`scrape`, `remote_write`). The execution order is: scrape config relabels → metric_relabel_configs → remote_write_relabel_configs.

## Key takeaways
- `if` field accepts a series selector for conditional relabeling (cleaner than chained regex matches)
- `regex` defaults to `.*` — be explicit when matching empty strings
- `replacement` supports `${1}` capture references; defaults to `$1`
- The `keep_if_equal` and `drop_if_equal` actions don't exist in upstream Prometheus (VM extension)
- Use `metric_relabel_configs` to drop expensive metrics **before** they're stored locally

## Quotes worth keeping
> "Relabeling is one of the most powerful but also one of the most confusing features of Prometheus-style monitoring."

## Connections
- Related to [[vmagent]] — vmagent applies these rules in the agent before remote_write
- Extends ideas in [[prometheus-relabeling-basics]]
- Confused me last week (see [[2026-04-29]] daily log) — remote_write_relabel_configs runs AFTER metric_relabel_configs, not before

## My take
The `if` filter is genuinely better than upstream Prometheus. Worth using even when it'd be possible to express the same logic with chained regex.

For the v1-ti-ops project specifically: we should standardize on `if` for all new relabeling rules.
