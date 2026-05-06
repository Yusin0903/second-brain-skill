---
tags: [tool, monitoring, victoriametrics]
updated: 2026-05-06
type: tool
maturity: refined
---

# vmagent

## TL;DR
VictoriaMetrics' lightweight Prometheus-compatible scraping agent. Designed for high cardinality at low memory cost. Forwards to remote VM cluster via `remote_write`.

## Context
We use vmagent in v1-ti-ops as the global metric collector. One vmagent per region, all forwarding to the central VM cluster via vmauth NLB.

## Mental model
Think of vmagent like a Python `asyncio` worker that:
- Polls scrape targets (like async HTTP fetches)
- Runs each scraped sample through a relabel pipeline (like a generator chain)
- Buffers in memory + WAL on disk (like a queue with disk overflow)
- Pushes to remote_write endpoints (like awaiting a coroutine that sends batches)

If you understand `asyncio.Queue` with bounded size + disk persistence, you understand vmagent's buffering.

## Gotchas
- `relabel_configs` runs **before** `remote_write_relabel_configs` — easy to mix up
- WAL on disk can grow unbounded if remote_write is slow — set `-remoteWrite.maxDiskUsagePerURL`
- Multi-tenancy via `-remoteWrite.tenantID` requires the receiver to be in cluster mode
- Killing vmagent loses in-memory buffer (anything not yet written to WAL)

## Configuration cheatsheet
```yaml
# scrape config
scrape_configs:
  - job_name: 'kubernetes-pods'
    relabel_configs:
      - if: '{__meta_kubernetes_namespace="monitoring"}'  # VM-specific
        action: keep

# remote_write
remote_write:
  - url: https://vmauth.example.com/insert/0/prometheus/api/v1/write
    bearer_token_file: /var/run/secrets/token
    queue_config:
      max_samples_per_send: 10000
      capacity: 100000
```

## Related
- [[victoriametrics-remote-write]]
- [[vmauth]]
- [[aws-nlb]] (we front vmauth with NLB)

## Sources
- [vmagent docs](https://docs.victoriametrics.com/vmagent/) — official reference
- [Relabeling cookbook](https://docs.victoriametrics.com/relabeling/) — see [[inbox/2026-05-06-relabeling]]
