# Hey, I'm Max

I build and run **Linux systems and private clouds**. My open source work focuses on **LLM inference on Kubernetes**.

## [AIBrix](https://github.com/vllm-project/aibrix) · Routing and observability

I built the gateway's [candidate selection stage](https://github.com/vllm-project/aibrix/pull/3292) and extended it to [disaggregated prefill and decode](https://github.com/vllm-project/aibrix/pull/3647). In a [test with 1,000 ready pods](https://github.com/vllm-project/aibrix/pull/3575), shortlisting 64 pods cut Redis commands per routing decision from **1,001 to 65**.

I proposed [routing requests by predicted latency](https://github.com/vllm-project/aibrix/issues/3751). As a first step, I built a [telemetry collector](https://github.com/vllm-project/aibrix/pull/3871) and a [Grafana dashboard](https://github.com/vllm-project/aibrix/pull/3996) to track time to first token, time per output token, and load imbalance across replicas.

I'm testing [a faster way to start vLLM replicas](https://github.com/vllm-project/aibrix/pull/4023). On a single NVIDIA L4, reusing compiled kernels and a saved startup plan cut engine initialization from **139.9 to 12.4 seconds**.

## [Kubernetes LeaderWorkerSet (LWS)](https://github.com/kubernetes-sigs/lws) · Failure recovery

I [fixed restart accounting](https://github.com/kubernetes-sigs/lws/pull/1249) so simultaneous worker failures count only once against the group's restart budget. I also made the controller [detect workers deleted or replaced while it was offline](https://github.com/kubernetes-sigs/lws/pull/1319).

For workloads scheduled with Volcano, I [fixed PodGroup cleanup](https://github.com/kubernetes-sigs/lws/pull/1367) during rolling updates and scale-down.

An evicted leader could [block its replacement indefinitely](https://github.com/kubernetes-sigs/lws/pull/1425). I fixed that in `Hash` mode and am now [extending recovery](https://github.com/kubernetes-sigs/lws/pull/1488) to failed workers in both modes and failed `Ordinal` leaders.

## [mcpvfs](https://github.com/pandacooming/mcpvfs)

I built this Go tool to mount MCP servers as read-only filesystems on macOS and Linux. Its private mode redacts sensitive fields and lets coding agents [summarize large query results locally](https://github.com/pandacooming/mcpvfs/tree/main/examples/postgres).

---

I've also fixed KV cache races in [llm-d Router](https://github.com/llm-d/llm-d-router/pulls?q=is%3Apr+author%3Apandacooming+is%3Amerged), made SDK session timeouts configurable in [JuiceFS](https://github.com/juicedata/juicefs/pull/7817), and fixed Claude routing in [Hermes Agent](https://github.com/NousResearch/hermes-agent/pull/134848).

> Live quietly. Build boldly. Make some noise.
