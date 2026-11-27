# Weekly AI PM Research Digest — 2026-11-27

Research publication window (inclusive, UTC): 2026-11-20T23:10:36.466020+00:00 to 2026-11-27T23:10:36.466020+00:00

## 1. Executive Summary

- 13 items met the hardware-native AI PM relevance threshold.
- Highest-scoring themes: ai infrastructure relevance, product strategy relevance, linkedin portfolio potential, big tech accelerator relevance.
- Prioritize items that change SDK roadmap, compiler support, serving cost, edge deployment confidence, or AI accelerator adoption.
- Add extra attention to GPU acceleration and AI-native engineering software when they connect to real workloads, metrics, trust, and customer adoption.
- Treat consumer AI news as signal only when it changes infrastructure, deployment, developer-platform, or enterprise product decisions.
- Use the top items to prepare interview stories around metrics, tradeoffs, roadmap sequencing, and customer constraints.
- Deep-dive candidate: DFly2: Turbocharging Long-Context Speculative Decoding by Sharing the Target's Sparsity.

## 2. Strategic Synthesis

- DeepSeek synthesis was enabled but failed: `JSONDecodeError: Expecting value: line 1 column 1 (char 0)`
- The report below uses deterministic fallback content.

## 3. Must-Focus Items This Week

Read these first. They are the highest-value items for AI infrastructure PM interview prep, product judgment, or hardware-native roadmap thinking.

### Focus 1: DFly2: Turbocharging Long-Context Speculative Decoding by Sharing the Target's Sparsity

- **Source:** arXiv cs.CL
- **Publication date:** 2026-11-25
- **Link:** https://arxiv.org/abs/2611.34776v1
- **Score:** 1.85/5
- **Why this is high value:** Directly relevant to serving efficiency, scheduling, latency, throughput, utilization, or inference cost.
- **Strategic relevance to Souvik's role:** Use this as broader AI infra signal: serving cost, latency, utilization, reliability, or platform adoption.
- **What to extract:** Decide whether serving-stack work should target latency, throughput, cost per token, autoscaling, or reliability first.
- **Interview angle:** Use this to discuss how an AI PM evaluates datacenter, agents through customer impact, measurable infra metrics, and roadmap tradeoffs.

### Focus 2: FlyingStart: Learned Cross-Token Warm Starts for Fixed-Point Decoding in Recurrent-Depth Language Models

- **Source:** arXiv cs.CL
- **Publication date:** 2026-11-25
- **Link:** https://arxiv.org/abs/2611.34492v1
- **Score:** 1.85/5
- **Why this is high value:** Directly relevant to serving efficiency, scheduling, latency, throughput, utilization, or inference cost.
- **Strategic relevance to Souvik's role:** Use this as broader AI infra signal: serving cost, latency, utilization, reliability, or platform adoption.
- **What to extract:** Decide whether serving-stack work should target latency, throughput, cost per token, autoscaling, or reliability first.
- **Interview angle:** Use this to discuss how an AI PM evaluates datacenter through customer impact, measurable infra metrics, and roadmap tradeoffs.

### Focus 3: Mixture-of-Loops Transformer

- **Source:** arXiv cs.CL
- **Publication date:** 2026-11-25
- **Link:** https://arxiv.org/abs/2611.34923v1
- **Score:** 1.78/5
- **Why this is high value:** Directly relevant to serving efficiency, scheduling, latency, throughput, utilization, or inference cost.
- **Strategic relevance to Souvik's role:** Use this as broader AI infra signal: serving cost, latency, utilization, reliability, or platform adoption.
- **What to extract:** Decide whether serving-stack work should target latency, throughput, cost per token, autoscaling, or reliability first.
- **Interview angle:** Use this to discuss how an AI PM evaluates datacenter, agents through customer impact, measurable infra metrics, and roadmap tradeoffs.

### Focus 4: LiveVAE: Causal Window Attention Makes Efficient Streaming Video VAE

- **Source:** arXiv cs.CV
- **Publication date:** 2026-11-25
- **Link:** https://arxiv.org/abs/2611.34912v1
- **Score:** 1.7/5
- **Why this is high value:** Directly relevant to serving efficiency, scheduling, latency, throughput, utilization, or inference cost.
- **Strategic relevance to Souvik's role:** Use this as broader AI infra signal: serving cost, latency, utilization, reliability, or platform adoption.
- **What to extract:** Decide whether to support a datatype or quantization path in the SDK, benchmarks, docs, and customer enablement.
- **Interview angle:** Use this to discuss how an AI PM evaluates quantization, datacenter through customer impact, measurable infra metrics, and roadmap tradeoffs.

### Focus 5: AliceAI-Foundation-80B-A3B-Base

- **Source:** arXiv cs.CL
- **Publication date:** 2026-11-25
- **Link:** https://arxiv.org/abs/2611.34529v1
- **Score:** 1.62/5
- **Why this is high value:** High overall score for this week's hardware-native AI PM filter.
- **Strategic relevance to Souvik's role:** Use this as broader AI infra signal: serving cost, latency, utilization, reliability, or platform adoption.
- **What to extract:** Decide whether this is a roadmap input, interview talking point, LinkedIn idea, or background reading.
- **Interview angle:** Use this to discuss how an AI PM evaluates agents through customer impact, measurable infra metrics, and roadmap tradeoffs.


## 4. Top 10 Ranked Briefing

| Rank | Item | Publication Date | Category | Score | Why It Matters |
|---:|---|---|---|---:|---|
| 1 | [DFly2: Turbocharging Long-Context Speculative Decoding by Sharing the Target's Sparsity](https://arxiv.org/abs/2611.34776v1) | 2026-11-25 | research_paper | 1.85/5 | To avoid the quadratic cost of dense attention over long contexts, models such as DeepSeek-V4 and Hy4 have turned natively sparse, and speculative decoding, which matters most where decoding is slowest, increasingly run... |
| 2 | [FlyingStart: Learned Cross-Token Warm Starts for Fixed-Point Decoding in Recurrent-Depth Language Models](https://arxiv.org/abs/2611.34492v1) | 2026-11-25 | research_paper | 1.85/5 | Recurrent-depth language models generate each token by iterating a shared block of layers until its hidden state converges. Inference methods for these models decide when to stop the iteration, yet every token still sta... |
| 3 | [Mixture-of-Loops Transformer](https://arxiv.org/abs/2611.34923v1) | 2026-11-25 | research_paper | 1.78/5 | Looped Transformers boost expressivity by reusing shared layers across loops, yet at the cost of efficiency. Pushing their expressivity-efficiency frontier requires rethinking the core mechanism connecting adjacent loop... |
| 4 | [LiveVAE: Causal Window Attention Makes Efficient Streaming Video VAE](https://arxiv.org/abs/2611.34912v1) | 2026-11-25 | research_paper | 1.7/5 | While video diffusion models have grown faster and increasingly streamable, the video VAE remains a primary latency bottleneck across interactive generation and editing pipelines. Existing VAEs and their acceleration me... |
| 5 | [AliceAI-Foundation-80B-A3B-Base](https://arxiv.org/abs/2611.34529v1) | 2026-11-25 | research_paper | 1.62/5 | We present AliceAI-Foundation-80B-A3B-Base, a mixture-of-experts language model with 80 billion total parameters and approximately 3 billion active parameters per token, trained from scratch at Yandex and released under... |
| 6 | [GLM-5.4: Toward Generalized Coding with Our First Loop Transformer](https://simonwillison.net/2026/Nov/23/glm-54/) | 2026-11-23 | builder_blog | 1.62/5 | GLM-5.4: Toward Generalized Coding with Our First Loop Transformer GLM 5.4 is now available from Chinese AI lab Z.ai. It's their first model to use a looped transformer architecture, which they describe like this: In a... |
| 7 | [Any-Rate: Half-Bit Multi-Precision LLM Quantization with Coded Bit-Planes](https://arxiv.org/abs/2611.34402v1) | 2026-11-25 | research_paper | 1.57/5 | Nested multi-precision quantization derives multiple precisions from a single checkpoint by reading only the leading bits of each weight, which makes it attractive for on-device deployment under varying memory and energ... |
| 8 | [Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation](https://arxiv.org/abs/2611.34907v1) | 2026-11-25 | research_paper | 1.55/5 | Real-time autoregressive video generators stream minutes of video and accept new prompts on the fly, but struggle to keep people, objects, and places consistent over a long interactive story. Agent systems provide such... |
| 9 | [Cut self-hosted LLM cost and latency with the distributed KV caching agent skill](https://aws.amazon.com/blogs/machine-learning/cut-self-hosted-llm-cost-and-latency-with-the-distributed-kv-caching-agent-skill/) | 2026-11-21 | company_blog | 1.55/5 | Self-hosting LLMs on GPUs means paying to recompute the same context on every turn. Distributed KV caching with Amazon ElastiCache can cut inference cost by up to 40% and time to first token by up to 80%. This post walk... |
| 10 | [One Model, Many Modes: Evolving System Prompt Ensembles for Creative Generation](https://arxiv.org/abs/2611.34760v1) | 2026-11-25 | research_paper | 1.5/5 | Preference-aligned LLMs can exhibit mode collapse, concentrating their output distributions around a narrow set of high-reward responses. This limits creative generation, which requires quality, novelty, and diversity.... |

## 5. Theme Map

### Graph Compilers, Runtime, and SDK Platform
- No high-signal item in this theme this week.

### Quantization, Numerics, and Model Compression
- **#7 Any-Rate: Half-Bit Multi-Precision LLM Quantization with Coded Bit-Planes** — score 1.57/5; source: arXiv cs.CL; link: https://arxiv.org/abs/2611.34402v1

### Edge, Automotive, and Industrial AI
- No high-signal item in this theme this week.

### Datacenter AI Infrastructure and Serving
- **#1 DFly2: Turbocharging Long-Context Speculative Decoding by Sharing the Target's Sparsity** — score 1.85/5; source: arXiv cs.CL; link: https://arxiv.org/abs/2611.34776v1
- **#2 FlyingStart: Learned Cross-Token Warm Starts for Fixed-Point Decoding in Recurrent-Depth Language Models** — score 1.85/5; source: arXiv cs.CL; link: https://arxiv.org/abs/2611.34492v1
- **#3 Mixture-of-Loops Transformer** — score 1.78/5; source: arXiv cs.CL; link: https://arxiv.org/abs/2611.34923v1
- **#4 LiveVAE: Causal Window Attention Makes Efficient Streaming Video VAE** — score 1.7/5; source: arXiv cs.CV; link: https://arxiv.org/abs/2611.34912v1
- **#8 Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation** — score 1.55/5; source: arXiv cs.CV; link: https://arxiv.org/abs/2611.34907v1

### GPU Acceleration and Technical Computing
- No high-signal item in this theme this week.

### AI for Engineering Software Workflows
- **#13 A Failure-Driven Data Flywheel for Post-Training Vision-Language-Action Models** — score 1.45/5; source: arXiv cs.AI; link: https://arxiv.org/abs/2611.34698v1

### Agents, RAG, Evals, and Safety
- **#1 DFly2: Turbocharging Long-Context Speculative Decoding by Sharing the Target's Sparsity** — score 1.85/5; source: arXiv cs.CL; link: https://arxiv.org/abs/2611.34776v1
- **#2 FlyingStart: Learned Cross-Token Warm Starts for Fixed-Point Decoding in Recurrent-Depth Language Models** — score 1.85/5; source: arXiv cs.CL; link: https://arxiv.org/abs/2611.34492v1
- **#3 Mixture-of-Loops Transformer** — score 1.78/5; source: arXiv cs.CL; link: https://arxiv.org/abs/2611.34923v1
- **#5 AliceAI-Foundation-80B-A3B-Base** — score 1.62/5; source: arXiv cs.CL; link: https://arxiv.org/abs/2611.34529v1
- **#6 GLM-5.4: Toward Generalized Coding with Our First Loop Transformer** — score 1.62/5; source: Simon Willison; link: https://simonwillison.net/2026/Nov/23/glm-54/


## 6. Research Papers Reading Queue

| Priority | Paper | Action | PM Reason |
|---:|---|---|---|
| 1 | [DFly2: Turbocharging Long-Context Speculative Decoding by Sharing the Target's Sparsity](https://arxiv.org/abs/2611.34776v1) | Read full paper | A PM should translate the update into cost per token, TTFT, throughput, utilization, reliability, and operational simplicity. |
| 2 | [FlyingStart: Learned Cross-Token Warm Starts for Fixed-Point Decoding in Recurrent-Depth Language Models](https://arxiv.org/abs/2611.34492v1) | Read full paper | A PM should translate the update into cost per token, TTFT, throughput, utilization, reliability, and operational simplicity. |
| 3 | [Mixture-of-Loops Transformer](https://arxiv.org/abs/2611.34923v1) | Skim | A PM should translate the update into cost per token, TTFT, throughput, utilization, reliability, and operational simplicity. |
| 4 | [LiveVAE: Causal Window Attention Makes Efficient Streaming Video VAE](https://arxiv.org/abs/2611.34912v1) | Skim | A PM should connect accuracy, latency, memory, and hardware support before treating the update as roadmap-ready. |
| 5 | [AliceAI-Foundation-80B-A3B-Base](https://arxiv.org/abs/2611.34529v1) | Skim | A PM should identify what customer workflow, roadmap bet, or competitive positioning this update could change. |
| 7 | [Any-Rate: Half-Bit Multi-Precision LLM Quantization with Coded Bit-Planes](https://arxiv.org/abs/2611.34402v1) | Skim | A PM should connect accuracy, latency, memory, and hardware support before treating the update as roadmap-ready. |
| 8 | [Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation](https://arxiv.org/abs/2611.34907v1) | Skim | A PM should frame the implication around deployment constraints: power, thermals, memory, latency, safety, and customer integration effort. |
| 10 | [One Model, Many Modes: Evolving System Prompt Ensembles for Creative Generation](https://arxiv.org/abs/2611.34760v1) | Skim | A PM should identify what customer workflow, roadmap bet, or competitive positioning this update could change. |
| 11 | [Under the Influence -- of What? A Controlled Evaluation of Influence Functions](https://arxiv.org/abs/2611.34373v1) | Skim | A PM should identify what customer workflow, roadmap bet, or competitive positioning this update could change. |
| 12 | [Meta-Amortized Cognitive Modeling](https://arxiv.org/abs/2611.31914v1) | Skim | A PM should translate the update into cost per token, TTFT, throughput, utilization, reliability, and operational simplicity. |

## 7. Big Tech, AI Lab, and Competitive Watch

### Google / DeepMind
- No high-signal tracked item this week.

### Meta
- [Meta-Amortized Cognitive Modeling](https://arxiv.org/abs/2611.31914v1) — score 1.47/5

### Amazon / AWS
- [Cut self-hosted LLM cost and latency with the distributed KV caching agent skill](https://aws.amazon.com/blogs/machine-learning/cut-self-hosted-llm-cost-and-latency-with-the-distributed-kv-caching-agent-skill/) — score 1.55/5

### Microsoft
- No high-signal tracked item this week.

### Apple
- No high-signal tracked item this week.

### OpenAI
- [GLM-5.4: Toward Generalized Coding with Our First Loop Transformer](https://simonwillison.net/2026/Nov/23/glm-54/) — score 1.62/5

### Anthropic
- [GLM-5.4: Toward Generalized Coding with Our First Loop Transformer](https://simonwillison.net/2026/Nov/23/glm-54/) — score 1.62/5

### NVIDIA
- No high-signal tracked item this week.


### AI Accelerator and Developer Platform Competitive Intelligence

No competitive-intelligence items crossed the threshold this week.

## 8. Model Zoo Watch

- **LiveVAE: Causal Window Attention Makes Efficient Streaming Video VAE** — ask what operators, graph patterns, quantization support, and demo value this model family stresses. https://arxiv.org/abs/2611.34912v1
- **GLM-5.4: Toward Generalized Coding with Our First Loop Transformer** — ask what operators, graph patterns, quantization support, and demo value this model family stresses. https://simonwillison.net/2026/Nov/23/glm-54/
- **Any-Rate: Half-Bit Multi-Precision LLM Quantization with Coded Bit-Planes** — ask what operators, graph patterns, quantization support, and demo value this model family stresses. https://arxiv.org/abs/2611.34402v1
- **Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation** — ask what operators, graph patterns, quantization support, and demo value this model family stresses. https://arxiv.org/abs/2611.34907v1
- **Cut self-hosted LLM cost and latency with the distributed KV caching agent skill** — ask what operators, graph patterns, quantization support, and demo value this model family stresses. https://aws.amazon.com/blogs/machine-learning/cut-self-hosted-llm-cost-and-latency-with-the-distributed-kv-caching-agent-skill/
- **One Model, Many Modes: Evolving System Prompt Ensembles for Creative Generation** — ask what operators, graph patterns, quantization support, and demo value this model family stresses. https://arxiv.org/abs/2611.34760v1
- **Under the Influence -- of What? A Controlled Evaluation of Influence Functions** — ask what operators, graph patterns, quantization support, and demo value this model family stresses. https://arxiv.org/abs/2611.34373v1

## 9. Portfolio Project Ideas

- **Compiler support matrix for edge AI models** — Build a matrix mapping model families to operators, quantization needs, and runtime support. Hardness: medium. Stack: Python, ONNX, PyTorch, SQLite, Markdown. Resume bullet: Built an AI accelerator model-zoo readiness tool for compiler and SDK roadmap planning.
- **Inference cost and latency benchmark dashboard** — Compare vLLM/TensorRT-LLM-style serving metrics across model sizes and batching assumptions. Hardness: medium-high. Stack: Python, FastAPI, SQLite, Streamlit or React. Resume bullet: Created an inference PM dashboard linking TTFT, throughput, memory, and cost per token to roadmap decisions.
- **Deep-dive teardown: DFly2: Turbocharging Long-Context Speculative Decoding by Sharing the Target's Sparsity** — Turn one weekly item into a product memo with customer, metric, roadmap, and competitive implications. Hardness: low-medium. Stack: Markdown, notebooks, source links. Resume bullet: Produced source-backed AI infrastructure product strategy briefs for executive-style decision making.

## 10. LinkedIn Post Ideas

### Option A: Broad weekly AI PM digest

This week's AI signal is less about novelty for its own sake and more about deployment judgment.

The items I would track as a hardware-native AI PM are the ones that connect model capability to serving cost, runtime maturity, developer adoption, and customer confidence.

My filter: what changes a roadmap decision, an SDK priority, or an infra metric?

Note: Use the completed deep-dive extraction sentence as the seed for the final post.

Sources:
- DFly2: Turbocharging Long-Context Speculative Decoding by Sharing the Target's Sparsity: https://arxiv.org/abs/2611.34776v1
- FlyingStart: Learned Cross-Token Warm Starts for Fixed-Point Decoding in Recurrent-Depth Language Models: https://arxiv.org/abs/2611.34492v1
- Mixture-of-Loops Transformer: https://arxiv.org/abs/2611.34923v1
- LiveVAE: Causal Window Attention Makes Efficient Streaming Video VAE: https://arxiv.org/abs/2611.34912v1

### Option B: Deep dive on one research paper or technical blog

One item worth a deeper look this week: DFly2: Turbocharging Long-Context Speculative Decoding by Sharing the Target's Sparsity.

The product question is not just whether the technique is technically impressive. It is whether it changes latency, memory, cost, reliability, or developer experience enough to affect a real deployment decision.

The PM move is to ask: what metric would prove this matters, and what customer workload would expose the tradeoff?

Note: Use the completed deep-dive extraction sentence as the seed for the final post.

Source: https://arxiv.org/abs/2611.34776v1

### Option C: Hardware-native AI PM angle

AI product strategy is increasingly constrained by the physical stack: silicon, memory bandwidth, compiler support, runtime scheduling, and serving economics.

That is the opportunity for hardware-native PMs. The best roadmap decisions connect customer-facing capability to what the hardware and software stack can actually sustain in production.

Source-backed items:
- DFly2: Turbocharging Long-Context Speculative Decoding by Sharing the Target's Sparsity: https://arxiv.org/abs/2611.34776v1
- FlyingStart: Learned Cross-Token Warm Starts for Fixed-Point Decoding in Recurrent-Depth Language Models: https://arxiv.org/abs/2611.34492v1
- Mixture-of-Loops Transformer: https://arxiv.org/abs/2611.34923v1
- LiveVAE: Causal Window Attention Makes Efficient Streaming Video VAE: https://arxiv.org/abs/2611.34912v1

Note: Use the completed deep-dive extraction sentence as the seed for the final post.

### Option D: Compiler / GPU / engineering AI angle

Compiler, GPU, and engineering-AI work can look like implementation detail until you view it through customer workflow adoption.

Operator coverage, acceleration portability, model zoo completeness, traceability, and benchmark quality all shape developer confidence. A missing graph pattern, weak GPU path, or untrusted AI assistant can become a product adoption blocker.

The PM question: which workloads should become forcing functions for platform completeness, customer demos, and roadmap proof?

Note: Use the completed deep-dive extraction sentence as the seed for the final post.

Sources:
- DFly2: Turbocharging Long-Context Speculative Decoding by Sharing the Target's Sparsity: https://arxiv.org/abs/2611.34776v1
- FlyingStart: Learned Cross-Token Warm Starts for Fixed-Point Decoding in Recurrent-Depth Language Models: https://arxiv.org/abs/2611.34492v1
- Mixture-of-Loops Transformer: https://arxiv.org/abs/2611.34923v1
- LiveVAE: Causal Window Attention Makes Efficient Streaming Video VAE: https://arxiv.org/abs/2611.34912v1


## 11. Interview Talking Points

- **DFly2: Turbocharging Long-Context Speculative Decoding by Sharing the Target's Sparsity:** Use this to discuss how an AI PM evaluates datacenter, agents through customer impact, measurable infra metrics, and roadmap tradeoffs.
- **FlyingStart: Learned Cross-Token Warm Starts for Fixed-Point Decoding in Recurrent-Depth Language Models:** Use this to discuss how an AI PM evaluates datacenter through customer impact, measurable infra metrics, and roadmap tradeoffs.
- **Mixture-of-Loops Transformer:** Use this to discuss how an AI PM evaluates datacenter, agents through customer impact, measurable infra metrics, and roadmap tradeoffs.
- **LiveVAE: Causal Window Attention Makes Efficient Streaming Video VAE:** Use this to discuss how an AI PM evaluates quantization, datacenter through customer impact, measurable infra metrics, and roadmap tradeoffs.
- **AliceAI-Foundation-80B-A3B-Base:** Use this to discuss how an AI PM evaluates agents through customer impact, measurable infra metrics, and roadmap tradeoffs.
- **GLM-5.4: Toward Generalized Coding with Our First Loop Transformer:** Use this to discuss how an AI PM evaluates agents through customer impact, measurable infra metrics, and roadmap tradeoffs.
- **Any-Rate: Half-Bit Multi-Precision LLM Quantization with Coded Bit-Planes:** Use this to discuss how an AI PM evaluates quantization, agents through customer impact, measurable infra metrics, and roadmap tradeoffs.
- **Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation:** Use this to discuss how an AI PM evaluates edge, datacenter, agents through customer impact, measurable infra metrics, and roadmap tradeoffs.

## Recommended Deep Dive of the Week

**Paper:** [DFly2: Turbocharging Long-Context Speculative Decoding by Sharing the Target's Sparsity — Hong Liu, Rui Cen, Junhan Shi, Lin Niu, Runzhi Fan, Zhaojing Zhou, Haodi Lei, Jiebin Zhang, Saiyong Yang, Junqiang Zheng, Zhenghai Xue, Guanghua Yu, Jianchen Zhu](https://arxiv.org/abs/2611.34776v1)
**Why this one:** It ranked highly this week. It ranks highly on ai infrastructure relevance, which makes it useful for separating infrastructure signal from general AI noise. Use it to practice converting a technical claim into a product decision.

### Reading protocol (20-30 min)
- [ ] Pass 1 (3 min): Abstract + conclusion only. Kill question: does this touch inference cost, latency, quantization, serving, or dev workflow? If no, stop.
- [ ] Pass 2 (10 min): Figures and tables only. Note the baseline, hardware, batch size, and sequence length behind the headline claim.
- [ ] Pass 3 (10 min): Method section at mechanism level. Name the tradeoff (memory vs compute, accuracy vs latency, generality vs speed). Skip all derivations.

### The extraction (fill this in — the deep dive is not done until this sentence is written)
> This paper showed ______ under conditions ______.
> This changes the ______ decision for ______ because ______.

### Benchmark skepticism check
- Baseline compared against: ______
- Hardware / batch size / seq length: ______
- Would the claim survive production conditions (vLLM-class baseline, realistic batch sizes)? ______

## 13. Source Index

- DFly2: Turbocharging Long-Context Speculative Decoding by Sharing the Target's Sparsity — arXiv cs.CL — https://arxiv.org/abs/2611.34776v1
- FlyingStart: Learned Cross-Token Warm Starts for Fixed-Point Decoding in Recurrent-Depth Language Models — arXiv cs.CL — https://arxiv.org/abs/2611.34492v1
- Mixture-of-Loops Transformer — arXiv cs.CL — https://arxiv.org/abs/2611.34923v1
- LiveVAE: Causal Window Attention Makes Efficient Streaming Video VAE — arXiv cs.CV — https://arxiv.org/abs/2611.34912v1
- AliceAI-Foundation-80B-A3B-Base — arXiv cs.CL — https://arxiv.org/abs/2611.34529v1
- GLM-5.4: Toward Generalized Coding with Our First Loop Transformer — Simon Willison — https://simonwillison.net/2026/Nov/23/glm-54/
- Any-Rate: Half-Bit Multi-Precision LLM Quantization with Coded Bit-Planes — arXiv cs.CL — https://arxiv.org/abs/2611.34402v1
- Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation — arXiv cs.CV — https://arxiv.org/abs/2611.34907v1
- Cut self-hosted LLM cost and latency with the distributed KV caching agent skill — AWS Machine Learning Blog — https://aws.amazon.com/blogs/machine-learning/cut-self-hosted-llm-cost-and-latency-with-the-distributed-kv-caching-agent-skill/
- One Model, Many Modes: Evolving System Prompt Ensembles for Creative Generation — arXiv cs.AI — https://arxiv.org/abs/2611.34760v1
- Under the Influence -- of What? A Controlled Evaluation of Influence Functions — arXiv cs.CL — https://arxiv.org/abs/2611.34373v1
- Meta-Amortized Cognitive Modeling — arXiv stat.ML — https://arxiv.org/abs/2611.31914v1
- A Failure-Driven Data Flywheel for Post-Training Vision-Language-Action Models — arXiv cs.AI — https://arxiv.org/abs/2611.34698v1
