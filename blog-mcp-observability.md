# Building Complete MCP Observability for Praxis AI Gateway

*How I added Prometheus metrics and structured audit logging to an enterprise AI gateway — from zero MCP visibility to a unified Grafana dashboard on OpenShift.*

---

## The Problem

[Praxis](https://github.com/praxis-proxy/ai) is an open-source AI gateway that routes MCP (Model Context Protocol) tool calls to backend servers. It parses JSON-RPC, validates headers, and routes requests to the right backend cluster. But until now, it had a blind spot: **zero MCP-specific observability**.

When a `tools/call` to `query_database` failed, all you'd see was:

```
HTTP 500 in the access log — no tool name, no session, no tenant, no latency.
```

The operator could answer *"did the proxy handle a request?"* but couldn't answer any of the questions that actually matter in production:

- **How much?** How many MCP tool calls are flowing through? What's the error rate?
- **How fast?** What's the p95 latency per tool? Is a specific backend degrading?
- **Who did what?** Which tenant called which tool, when, and what happened?
- **What went wrong?** Which specific call failed, and why was it rejected?

Competing gateways (Kong, Portkey) ship MCP-specific metrics out of the box. This gap blocks production adoption for any team that needs SLO-based alerting on tool call traffic.

I set out to close this gap with two PRs:

- [**PR #2030**](https://github.com/praxis-proxy/ai/pull/2030) — 4 Prometheus metrics (answers "how much?" and "how fast?")
- [**PR #2211**](https://github.com/praxis-proxy/ai/pull/2211) — 3 structured audit log events (answers "who did what?" and "what went wrong?")

Together, they deliver complete MCP observability.

---

## What I Built

### Two complementary layers

| Layer | PR | What it answers | Mechanism |
|-------|-----|----------------|-----------|
| **Metrics** | [#2030](https://github.com/praxis-proxy/ai/pull/2030) | How many? How fast? What error rate? | 4 Prometheus metrics on `:9902/metrics` |
| **Audit logs** | [#2211](https://github.com/praxis-proxy/ai/pull/2211) | Who called what, when, with what result? | 3 structured `tracing::info!` events → Loki |

Why both? Because **metrics tell you something is wrong, and audit logs tell you exactly what happened.**

Prometheus says "1 rejection: invalid_params." But it doesn't tell you *which tenant* was responsible. The audit log does: `tenant="test-tenant-2"`. Without metrics, you don't know something is wrong. Without audit logs, you can't pinpoint who was affected or build the incident timeline.

### The 4 Prometheus Metrics (PR #2030)

| Metric | Type | Labels | Question it answers |
|--------|------|--------|-------------------|
| `praxis_mcp_requests_total` | Counter | method, protocol_version | How many MCP requests by method? |
| `praxis_mcp_tool_calls_total` | Counter | tool, cluster, transport_status | Which tools are called, on which backend, how often? |
| `praxis_mcp_tool_call_duration_seconds` | Histogram | tool, cluster | How fast is each tool? What's the p50/p95/p99? |
| `praxis_mcp_filter_rejections_total` | Counter | method, reason | How many requests are being rejected, and why? |

All label values are bounded to prevent cardinality explosion: methods and rejection reasons use closed allowlists, protocol versions use a fixed allowlist, and tool names are truncated to 64 characters with a process-wide 512-entry admission cap.

### The 3 Audit Log Events (PR #2211)

| Event | Phase | When emitted | Key fields |
|-------|-------|-------------|-----------|
| `mcp.call.completed` | Response | `tools/call` upstream responds | tool name, status, latency, cluster, tenant |
| `mcp.call.rejected` | Request | Filter rejects before upstream | rejection reason, method, tenant |
| `mcp.call.initiated` | Request | Non-tool methods pass filter | method, session ID, tenant |

Each event is a structured JSON record emitted to stdout at `INFO` level, routed through OpenShift's logging stack (Vector → Loki) for querying and dashboards.

---

## Architecture

Here's how the two layers fit together on an OpenShift cluster:

![Praxis MCP Metrics Architecture](https://raw.githubusercontent.com/redhat-telco-guy/praxis-mcp-observability/feat/mcp-metrics/upstream-pr/architecture-metrics.png)

```
                    ┌─────────────────────────────────────────────┐
                    │          OpenShift Cluster                   │
                    │                                             │
  ┌──────────┐     │  ┌───────────────────┐     ┌─────────────┐  │
  │  Client   │────▶│  │  Praxis AI Gateway │────▶│ MCP backends│  │
  │ (curl/SDK)│     │  │                   │     │ (3 servers) │  │
  └──────────┘     │  │  ┌─────────────┐  │     └─────────────┘  │
                    │  │  │ MCP Filter  │  │                      │
                    │  │  │             │  │                      │
                    │  │  │ metrics.rs  │◀─── PR #2030: 4 prom   │
                    │  │  │             │  │   metrics            │
                    │  │  │ audit.rs    │◀─── PR #2211: 3 struct  │
                    │  │  │             │  │   log events         │
                    │  │  └─────────────┘  │                      │
                    │  │                   │                      │
                    │  │  :9902/metrics ───┼──▶ Prometheus ──┐    │
                    │  │                   │                 │    │
                    │  │  stdout ──────────┼──▶ Vector ──▶ Loki  │
                    │  │  (audit events)   │   (CLF)     │  │    │
                    │  └───────────────────┘             │  │    │
                    │                                    │  │    │
                    │  ┌──────────────────────────────┐  │  │    │
                    │  │          Grafana              │  │  │    │
                    │  │  Sections 1-3: Prometheus ◀───┘  │    │
                    │  │  Section 4:    Loki ◀─────────────┘    │
                    │  └──────────────────────────────┘         │
                    └─────────────────────────────────────────────┘
```

The data flows through two parallel paths. Prometheus scrapes the `:9902/metrics` endpoint every 15 seconds for the counter and histogram data. Meanwhile, structured audit events go to stdout, where OpenShift's ClusterLogForwarder (Vector) picks them up, filters for `mcp.call.*` events, and ships them to LokiStack. Both streams feed into Grafana.

### Two-Phase Audit Model

The audit system uses Praxis's `filter_state` API to carry metadata across the request/response boundary — the same mechanism the proxy uses internally, keyed by filter instance to avoid collisions:

```
  Request arrives
       │
       ├── Is it tools/call?
       │     ├── YES: passes validation?
       │     │    ├── YES: store AuditState in filter_state ──────┐
       │     │    └── NO:  emit_rejected() → mcp.call.rejected   │
       │     │                                                     │
       │     └── NO (tools/list, initialize, ping...):            │
       │          emit_non_tool() → mcp.call.initiated            │
       │                                                           │
       ▼                                                           │
  Response arrives (tools/call only)                              │
       │                                                           │
       └── Read back AuditState ◀──────────────────────────────────┘
           Compute latency from start_time
           emit_completed() → mcp.call.completed
```

---

## The Grafana Dashboard — Seeing It All Together

Both PRs feed a single Grafana dashboard that tells the MCP observability story in four sections. Here's the full dashboard from our live OCP test cluster:

### Section 1 — MCP Traffic

*"How much MCP traffic is flowing through, and how healthy is it?"*

![Section 1 — MCP Traffic](https://raw.githubusercontent.com/redhat-telco-guy/praxis-mcp-observability/feat/audit-logging/upstream-pr/screenshots/section1-mcp-traffic.jpg)

This section gives you the high-level picture at a glance: total requests, total tool calls, rejection count, and average latency — all powered by Prometheus. The pie charts break down traffic by MCP method and rejection reason.

### Section 2 — Tool Intelligence

*"Which tools are hot? Which backends are they hitting? What's the latency profile?"*

![Section 2 — Tool Intelligence](https://raw.githubusercontent.com/redhat-telco-guy/praxis-mcp-observability/feat/audit-logging/upstream-pr/screenshots/section2-tool-intelligence.jpg)

Here's where you see per-tool detail. The Tool Call Distribution bar gauge shows `get_weather=3`. The Avg Latency by Tool panel shows `get_weather=0.134s`. You know which tools are active and what their latency looks like. But you can't dig deeper from here — you can't ask "which of those 3 calls was slowest?" or "who sent them?" The metric just says "3" — it's a running total.

That's where Section 4 comes in.

### Section 3 — Traffic Over Time

*"Is anything changing? Are we seeing spikes, degradation, or new patterns?"*

![Section 3 — Traffic Over Time](https://raw.githubusercontent.com/redhat-telco-guy/praxis-mcp-observability/feat/audit-logging/upstream-pr/screenshots/section3-traffic-over-time.jpg)

Stacked bar charts show requests and tool calls over time. The latency curves give you p50/p95/p99 — essential for spotting degradation trends before they become incidents.

### Section 4 — Audit Trail (the new part)

*"What exactly happened? Show me the individual events."*

![Section 4 — Audit Trail](https://raw.githubusercontent.com/redhat-telco-guy/praxis-mcp-observability/feat/audit-logging/upstream-pr/screenshots/section4-audit-trail.jpg)

This is where the audit logs shine. The Recent Audit Events panel shows each individual call. One entry reads:

```
mcp_name="get_weather", mcp_duration_ms=153, tenant="loki-verify",
mcp_cluster="weather-mcp", mcp_upstream_status=200
```

That's one specific call — you know who made it, when, how long it took, and what happened. Scroll through and the detail emerges: three completed calls with latencies of 153ms, 118ms, and 130ms — spread across tenants `loki-verify` and `test-tenant-1`.

The Rejections by Tenant panel tells you `test-tenant-2` was responsible for the rejection that Prometheus only labeled as `invalid_params`.

The dashboard flows naturally: aggregate health → tool-level intelligence → temporal patterns → individual event forensics.

---

## Live Results from OCP

Everything was tested on a live AWS OCP 4.17 cluster with mock MCP backends (weather, calculator, translator).

### Raw Prometheus Output

```
# TYPE praxis_mcp_requests_total counter
praxis_mcp_requests_total{method="tools/call",protocol_version="2025-11-25"} 30
praxis_mcp_requests_total{method="tools/list",protocol_version="unknown"} 6

# TYPE praxis_mcp_tool_calls_total counter
praxis_mcp_tool_calls_total{tool="get_weather",cluster="weather-mcp",transport_status="ok"} 14
praxis_mcp_tool_calls_total{tool="translate",cluster="translator-mcp",transport_status="ok"} 6
praxis_mcp_tool_calls_total{tool="add",cluster="calculator-mcp",transport_status="ok"} 6
praxis_mcp_tool_calls_total{tool="multiply",cluster="calculator-mcp",transport_status="ok"} 3

# TYPE praxis_mcp_filter_rejections_total counter
praxis_mcp_filter_rejections_total{method="tools/call",reason="invalid_params"} 9

# TYPE praxis_mcp_tool_call_duration_seconds summary
praxis_mcp_tool_call_duration_seconds_sum{tool="get_weather",cluster="weather-mcp"} 2.117
praxis_mcp_tool_call_duration_seconds_count{tool="get_weather",cluster="weather-mcp"} 14
```

### Live Audit Events

**Completed tool call** (200 OK, 130ms):
```
mcp.call.completed log_type="mcp_audit" mcp_method="tools/call"
  mcp_name="get_weather" mcp_outcome="ok" mcp_upstream_status=200
  mcp_duration_ms=130 mcp_cluster="weather-mcp" tenant="test-tenant-1"
```

**Rejected call** (missing tool name):
```
mcp.call.rejected log_type="mcp_audit" mcp_method="tools/call"
  mcp_outcome="rejected" mcp_rejection_reason="invalid_params"
  tenant="test-tenant-2"
```

**Initiated non-tool** (tools/list):
```
mcp.call.initiated log_type="mcp_audit" mcp_method="tools/list"
  mcp_outcome="initiated" tenant="test-tenant-3"
```

### What a Structured Audit Event Looks Like

```json
{
  "timestamp": "2026-11-23T14:32:47.028Z",
  "level": "INFO",
  "target": "praxis_ai::mcp_audit",
  "fields": {
    "message":              "mcp.call.completed",
    "log_type":             "mcp_audit",
    "mcp_method":           "tools/call",
    "mcp_name":             "get_weather",
    "mcp_session_id":       "sess_abc123",
    "mcp_protocol_version": "2026-11-05",
    "mcp_outcome":          "ok",
    "mcp_upstream_status":  200,
    "mcp_duration_ms":      101,
    "mcp_cluster":          "weather-mcp",
    "tenant":               "acme-corp"
  }
}
```

---

## Design Decisions Worth Noting

**Cardinality bounding everywhere.** Every label value is bounded. Methods and rejection reasons use closed allowlists. Unknown MCP methods map to `"other"`. Protocol versions use a fixed allowlist of recognized spec versions. Tool names are truncated to 64 characters with a process-wide 512-entry admission cap. This follows the same patterns used by Praxis's existing LLM metrics.

**Verified tenant identity.** The audit tenant field comes from `ctx.extensions.get::<StateOwner>()` — a verified identity set by the `state_owner` filter after authentication. It does not trust raw client headers. When no `state_owner` filter is configured, the field is simply omitted.

**Log metadata, never content.** Following Praxis conventions, audit events carry sizes, counts, IDs, status codes, and bounded classification fields. Request bodies, tool arguments, and provider error messages stay out of logs. Resource URIs (which may contain credentials) are explicitly suppressed from the name field.

**No new dependencies.** Both the `metrics` and `tracing` crates are already in the workspace. The implementation adds zero new crate dependencies.

**Structured tracing, not a separate output.** Structured fields in the existing tracing pipeline are cheaper than a separate I/O path. Log collectors (Vector, Fluentd) filter on `log_type = "mcp_audit"` with zero overhead.

**`filter_state` for cross-phase carry-over.** The typed `filter_state` API (keyed by `current_filter_id`) is the Praxis-idiomatic way to carry per-request state across the request → response boundary. No metadata key collisions, no string parsing. Two MCP filter instances in the same pipeline each track their own tool call independently.

---

## The Audit Log Pipeline on OpenShift

Getting structured logs from Praxis stdout to Grafana dashboards requires the OpenShift logging stack:

```
Praxis pod stdout
       │
       ▼
  ClusterLogForwarder (Vector)
       │
       ├── parse-json filter (parse container log JSON)
       ├── audit-only filter (drop non mcp.call.* lines)
       └── prune-fields filter (strip noisy k8s annotations)
       │
       ▼
  LokiStack (openshift-logging)
       │
       ├──▶ Grafana (Loki datasource, Section 4 audit panels)
       ├──▶ OCP Console (Observe → Logs)
       └──▶ ACS (StackRox runtime policy alerts)
```

The `audit-only` filter keeps things clean — only `mcp.call.*` events make it to Loki. Everything else stays in the standard container log stream.

---

## What I Learned

**Rust's borrow checker is your friend, eventually.** The initial implementation used `Option<&str>` for the tenant field, which caused E0502 borrow conflicts when `ctx` was later borrowed mutably. The fix: `.to_owned()` only on the `tools/call` path that actually needs ownership, borrowing everywhere else. The borrow checker forced me into a more efficient design — rejection and non-tool paths now allocate zero strings for the tenant.

**OCP-native testing beats local builds.** I built the entire test infrastructure on-cluster: a 7-stage CI job (clippy, rustfmt, rustdoc, tests, lint-xtask), container image builds, and live verification with mock MCP backends. No local Rust toolchain needed. The CI script uploads local source files as a ConfigMap, clones the PR branch, overlays the files, and runs all checks.

**Review feedback makes code better.** The maintainer (shaneutt) caught that the original tenant field came from a raw client header — trivially spoofable. The fix was to use Praxis's `StateOwner` mechanism, which is populated by the authentication layer. CodeRabbit caught that resource URIs could leak credentials into audit logs. Both were real security issues that the review process surfaced.

---

## Try It Yourself

Both PRs target [praxis-proxy/ai](https://github.com/praxis-proxy/ai). Once merged, any Praxis deployment with the MCP filter gets these metrics and audit events automatically.

To test it on your own OCP cluster, check out the [praxis-mcp-observability](https://github.com/redhat-telco-guy/praxis-mcp-observability) repo — it has everything: build scripts, deployment manifests, mock MCP servers, traffic generators, and the Grafana dashboard JSON.

---

## Links

- **Metrics PR:** [praxis-proxy/ai#2030](https://github.com/praxis-proxy/ai/pull/2030)
- **Audit PR:** [praxis-proxy/ai#2211](https://github.com/praxis-proxy/ai/pull/2211)
- **Issue:** [praxis-proxy/ai#1975](https://github.com/praxis-proxy/ai/issues/1975)
- **Test infrastructure:** [redhat-telco-guy/praxis-mcp-observability](https://github.com/redhat-telco-guy/praxis-mcp-observability)

---

*Puneet Marhatha — Red Hat*
*December 2026*
