# Yue Wu

Assistant Professor, School of Digital Economy and Management, Nanjing University  
Ph.D. in Economics (Renmin University of China, 2023) · B.S. in Mathematics & Applied Mathematics · B.A. in Economics

I study **AI economics, statistical auditing, and causal evaluation of language models**—combining applied econometrics and experimental design with white-box interventions on post-trained models (in collaboration with **[Elias S. Wells](https://github.com/eliasruntime)**).

## Featured Open-Source & Joint Research (with [Elias S. Wells](https://github.com/eliasruntime))

- **[llm-eval-silent-traps (v0.4.0)](https://github.com/ada-yuewu/llm-eval-silent-traps)** — Ten paired diagnostics for LLM evaluations in typed Python 3.11+ (MIT, zero runtime dependencies). The new `silent-traps cascade-audit` command tracks greedy CoT divergence. Other checks cover calibration, off-list mass, KV-cache parity, phantom fixes and GQA interference. On 256 shared synthetic tasks with dense BF16 Llama-3-8B-Instruct and Qwen2.5-7B-Instruct, replacing batch peers at fixed batch size 8 yielded **76/435** divergent trajectories when left-padding width changed and **0/77** when it stayed fixed.
- **[kv-attribution-inversion](https://github.com/ada-yuewu/kv-attribution-inversion)** — Reproducible data pack (486 automated checks) and minimal hook accompanying *Right Decision, Wrong Source: Mid-Layer Attention Redirection and Intra-GQA Non-Additive Interference in Post-Trained Prefix KV-Caches*.

## Links

- Academic homepage: https://ada-yuewu.github.io
- Institutional profile: https://sdem.nju.edu.cn/wy/main.htm
- ORCID: https://orcid.org/0009-0003-1767-0238
- Email: yuewu.academic@gmail.com
