# Hey, I'm Max

I build and run Linux systems and private clouds. My open source work focuses on **LLM inference on Kubernetes**.

## [AIBrix](https://github.com/vllm-project/aibrix)

- **Gateway routing** · In a 1,000-pod test, my 64-pod shortlist cut Redis commands per decision from **1,001 to 65**.
- **Observability** · I built gateway telemetry and a Grafana dashboard for token latency and replica load.

> **In progress** · On one NVIDIA L4, vLLM engine initialization fell from **139.9 s to 12.4 s** with a warm cache.

<details>
<summary>Design notes and pull requests</summary>

- I extended [candidate selection](https://github.com/vllm-project/aibrix/pull/3292) to [disaggregated prefill and decode](https://github.com/vllm-project/aibrix/pull/3647). The [routing test](https://github.com/vllm-project/aibrix/pull/3575) compares a shortlist of 64 with all 1,000 ready pods.
- My [proposal for latency-based routing](https://github.com/vllm-project/aibrix/issues/3751) starts with a [telemetry collector](https://github.com/vllm-project/aibrix/pull/3871) and a [Grafana dashboard](https://github.com/vllm-project/aibrix/pull/3996) for time to first token, time per output token, and replica load.
- The [vLLM startup example](https://github.com/vllm-project/aibrix/pull/4023) reuses compiled kernels and a saved startup plan.

</details>

## [LeaderWorkerSet (LWS)](https://github.com/kubernetes-sigs/lws)

- **Restart budgets** · Simultaneous worker failures now count only once against the group's restart budget.
- **Failure recovery** · I fixed missed worker deletions during downtime and a deadlock after `Hash` leader eviction.
- **Volcano** · Kubernetes now cleans up stale PodGroups after rolling updates and scale-down.

> **In progress** · I'm extending recovery to failed workers in both modes and to failed `Ordinal` leaders.

<details>
<summary>Recovery and scheduling pull requests</summary>

- I changed [restart accounting](https://github.com/kubernetes-sigs/lws/pull/1249) and added checks for [workers deleted or replaced while the controller was offline](https://github.com/kubernetes-sigs/lws/pull/1319).
- I [unblocked replacement leaders after eviction](https://github.com/kubernetes-sigs/lws/pull/1425). My [follow-up PR](https://github.com/kubernetes-sigs/lws/pull/1488) covers pods that enter `Failed` without a container restart.
- I made leader pods [own their Volcano PodGroups](https://github.com/kubernetes-sigs/lws/pull/1367) so Kubernetes can remove stale groups automatically.

</details>

## [mcpvfs](https://github.com/pandacooming/mcpvfs)

I built this Go tool to mount MCP servers as read-only filesystems on macOS and Linux. Its `--private` mode redacts sensitive fields and lets agents [analyze results locally](https://github.com/pandacooming/mcpvfs/tree/main/examples/postgres).

---

**Other work** · [llm-d Router](https://github.com/llm-d/llm-d-router/pulls?q=is%3Apr+author%3Apandacooming+is%3Amerged) (KV cache races) · [JuiceFS](https://github.com/juicedata/juicefs/pull/7817) (SDK session timeouts) · [Hermes Agent](https://github.com/NousResearch/hermes-agent/pull/134848) (Claude routing)

*Live quietly. Build boldly. Make some noise.*
