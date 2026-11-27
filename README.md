<div align="center">

### LLM Evaluation · Multi-Turn Agents · RL Training Data

I study how to evaluate an agent’s tool calls and use the record of those interactions as training data.

MSc student in Data Science at **City University of Hong Kong**

[EvalScope contributions](#evalscope) &nbsp;·&nbsp; [Trace2Batch](#trace2batch) &nbsp;·&nbsp; [Contact](mailto:t.jiahao@outlook.com)

</div>

---

I’m looking for **roles in LLM and agent evaluation**. Most of my open-source work goes into **ModelScope’s EvalScope**. As of November 27, 2026, the project has merged **39 of my pull requests**. [Merged pull requests](https://github.com/modelscope/evalscope/pulls?q=is%3Apr+is%3Amerged+author%3AJiahaoTanXX)

## Selected projects

### [EvalScope](https://github.com/modelscope/evalscope)

When I ran the published **ProcessBench** subset F1 scores through EvalScope, Qwen came out ahead of Llama, reversing their order in the paper. EvalScope weighted each subset by its question count. GSM8K has 400 questions and the other three have 1,000 apiece. I changed the overall F1 calculation to give all four subsets equal weight, as the paper does. The regression test checks both models’ scores when the report is generated and again when it’s reloaded. [PR #2182](https://github.com/modelscope/evalscope/pull/2182)

| Model | Sample-weighted (original) | Equal subset weights (corrected) |
| :--- | ---: | ---: |
| Llama-3.1-70B-Instruct | 48.78% | **52.70%** |
| Qwen2.5-14B-Instruct | 49.21% | **52.22%** |

- I added native support for 19 **LawBench** tasks covering 9,500 Chinese legal examples. Users can select tasks for zero-shot evaluation and see the aggregate scores. [PR #2025](https://github.com/modelscope/evalscope/pull/2025)
- In **BFCL v4**, one run of a sample could leave the simulated tools in the wrong state for the next. I isolated that state for each rollout and scoring call. In SkillsBench, I fixed a race that could lose verifier logs and reward files when samples ran concurrently. [BFCL #1989](https://github.com/modelscope/evalscope/pull/1989) · [SkillsBench #2174](https://github.com/modelscope/evalscope/pull/2174)
- EvalScope now computes the full **pass@k** curve incrementally. In my local benchmark of 32 questions with 512 generations each, aggregation took 11.3 ms, down from 551 ms. [PR #2168](https://github.com/modelscope/evalscope/pull/2168)
- I corrected how three **speech recognition benchmarks** score empty reference transcripts. If a model produces words during silence, those words now count as insertions in the corpus word error rate. [PR #2199](https://github.com/modelscope/evalscope/pull/2199)

### [Trace2Batch](https://github.com/JiahaoTanXX/Trace2Batch)

**Trace2Batch builds reinforcement learning samples from multi-turn agent trajectories and diagnoses failed merges.**

After a tool call, the server usually rebuilds the next prompt from the conversation history. The text can look identical and still tokenize differently the second time. If the IDs no longer match what the model sampled, a single trajectory splits across training rows and the trainer processes the same history more than once.

| Study | Evidence |
| :--- | :--- |
| Offline diagnosis | I simulated 107,848 merge attempts using 900 public trajectories and 5 tokenizers from 4 model families. In all 54,391 failures, the chat template had rewritten the history. |
| Paired vLLM experiment | Preserving sampled token IDs let me merge **all 528 trajectories** into one row per trajectory across Qwen2.5-1.5B and Qwen3-0.6B. With the same trajectories and patched templates, re-rendering gave full-trajectory merge rates of 63.6% and 77.3%, respectively. |
| Tool-use GRPO | Four Qwen3-0.6B training runs produced 15,360 rollouts. Both collection methods reached about 78% success on held-out tasks. Parameter updates took **1.24–1.71× as long** with re-rendered history as with preserved token IDs. |

**What I built**

- The sample builder runs without third-party dependencies. Its companion diagnostic finds the first token where two sequences differ and identifies whether the difference came from the chat template or from re-tokenizing.
- A recorder carries sampled token IDs from one turn to the next. I also ran multi-turn GRPO experiments with vLLM and published the per-step training logs and held-out evaluation results in the repository.

[Recorder source](https://github.com/JiahaoTanXX/Trace2Batch/blob/main/trace2batch/tito.py) · [Template study](https://github.com/JiahaoTanXX/Trace2Batch/blob/main/experiments/template_prefix/REPORT.md) · [vLLM experiment](https://github.com/JiahaoTanXX/Trace2Batch/blob/main/experiments/tito_vllm/REPORT.md) · [GRPO experiment](https://github.com/JiahaoTanXX/Trace2Batch/blob/main/experiments/grpo/REPORT.md)

## Other open-source contributions

**Microsoft Agent Lightning**

- Agent Lightning merged two of my fixes. One checks before training that verl will use the full validation set. The other makes the LLM Gateway return HTTP 400 for non-object JSON request bodies. [PR #676](https://github.com/microsoft/agent-lightning/pull/676) · [PR #587](https://github.com/microsoft/agent-lightning/pull/587)
- My Trace2Batch experiments led me to propose reporting whether a trajectory merge failed because the template rewrote the history or because the text was tokenized again. [Issue #645](https://github.com/microsoft/agent-lightning/issues/645)

## Background

**City University of Hong Kong** — MSc in Data Science, 2026–2028 (expected)  
**South China Agricultural University** — Bachelor’s in Software Engineering, 2021–2025 · GPA 90/100 · Outstanding Graduate

---

If you’re hiring for model evaluation or want to compare notes on open-source benchmarks or multi-turn agent experiments, email me at either address.  
**[t.jiahao@outlook.com](mailto:t.jiahao@outlook.com)** · [tanjiahaoxx@163.com](mailto:tanjiahaoxx@163.com)
