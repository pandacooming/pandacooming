# Hey, I'm Max

I build and run **Linux systems and private clouds**. Lately, I've been working on **LLM inference on Kubernetes**, especially how to route requests, measure latency, and recover from worker failures.

## What I'm building

**[mcpvfs](https://github.com/pandacooming/mcpvfs)** is a Go tool I built to mount MCP servers as read-only filesystems on macOS and Linux. Coding agents can browse tools and resources with familiar shell commands.

With `--private`, mcpvfs redacts sensitive fields and keeps large results on disk. In this [PostgreSQL example](https://github.com/pandacooming/mcpvfs/tree/main/examples/postgres), an agent uses `jq` to process 5,000 customer records locally and sends the model a revenue summary by plan.

## Selected contributions

- **[AIBrix](https://github.com/vllm-project/aibrix)** · Reduced [routing overhead](https://github.com/vllm-project/aibrix/pull/3254) and added [streaming latency metrics](https://github.com/vllm-project/aibrix/pull/3903) at the gateway.
- **[LeaderWorkerSet](https://github.com/kubernetes-sigs/lws)** · Fixed [group recovery](https://github.com/kubernetes-sigs/lws/pull/1319) when a worker disappears while the controller is offline.
- **[llm-d Router](https://github.com/llm-d/llm-d-router)** · Fixed a [race between KV cache indexing and eviction](https://github.com/llm-d/llm-d-router/pull/4006) in Redis.
- **[JuiceFS](https://github.com/juicedata/juicefs)** · Made the [session timeout](https://github.com/juicedata/juicefs/pull/7817) configurable in the Python and Java SDKs.
- **[Hermes Agent](https://github.com/NousResearch/hermes-agent)** · Fixed [request routing for Claude models](https://github.com/NousResearch/hermes-agent/pull/134848) through OpenCode Go.

> Live quietly. Build boldly. Make some noise.
