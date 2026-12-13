# durable-inference

We work on letting long-running LLM inference requests survive failures. A request that is interrupted partway through, because a pod dies, a deploy rolls, or a scheduler evicts it, should finish where it left off instead of starting over. Our focus is checkpointing and resuming generation, and fault injection to test both.

Most of the work goes upstream to [llm-d](https://github.com/llm-d), around resumable generation ([llm-d/llm-d-async#519](https://github.com/llm-d/llm-d-async/issues/519)).

## Projects

- **[resume-verify](https://github.com/durable-inference/resume-verify)** checks, against a real vLLM server, whether a resumed generation reproduces the uninterrupted one. On Qwen3 with batch invariance on, a token-exact resume matched the uninterrupted output in 60 of 60 cases. A text resume that was cut during reasoning failed in 33 of 33, because the chat template closes the `<think>` block.

## People

Yichen Zhou ([@YichenZhou113](https://github.com/YichenZhou113)) and Adalyn Lou ([@HomieL](https://github.com/HomieL))
