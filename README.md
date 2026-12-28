<p>
<picture>
  <!-- wide first: with a fixed theme, GitHub rewrites every dark source to match always, and the first one wins -->
  <source media="(prefers-color-scheme: dark) and (min-width: 601px)" srcset="assets/hero-night.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-night-tall.svg">
  <source media="(max-width: 600px)" srcset="assets/hero-day-tall.svg">
  <img src="assets/hero-day.svg" width="100%" alt="Koki Shibata. A snow-covered peak in New Zealand by day, or Tokyo Tower at night in dark mode.">
</picture>
</p>

I’m an ASIC designer in Tokyo. I write RTL in SystemVerilog. I also work on running language models that don’t fit in GPU memory.

Master’s in electrical engineering, University of Tokyo.

### CRISP

**Runs Llama 3.1 70B in FP16 on one 16&nbsp;GB V100.** The full weights stay in CPU memory. The CPU computes the largest input channels exactly, and the GPU covers the rest with a low-rank approximation. Decode throughput is 3.8× that of llama.cpp and 23× that of Hugging Face Accelerate offload. The first token takes longer than with llama.cpp, 44&nbsp;s against 21&nbsp;s for a 128-token prompt.

<p>
<picture>
  <source media="(prefers-color-scheme: dark) and (min-width: 601px)" srcset="assets/crisp-dark.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/crisp-dark-tall.svg">
  <source media="(max-width: 600px)" srcset="assets/crisp-light-tall.svg">
  <img src="assets/crisp-light.svg" width="100%" alt="How CRISP splits one matrix product. The largest half of the inputs goes to the CPU, which holds all 140 GB of weights and uses only the matching columns, exactly. The rest goes to the GPU, which holds two thin matrices, 6 GB, that stand in for the weights. The two results are added to give the output.">
</picture>
<br>
<sub>One matrix product, slowed down. The input is an example.</sub>
</p>

The split into exact top inputs and a low-rank rest comes from [R-Sparse](https://arxiv.org/abs/2504.19449). CRISP runs the exact part on the CPU and fits the low-rank part to the inputs left for the GPU. On Llama 3.1 8B, perplexity is level with an R-Sparse baseline at 50% sparsity and lower above it.

[CRISP: Partitioning LLM Inference Across Main Memory and HBM](https://doi.org/10.1109/aicas69579.2026.11761569), AICAS&nbsp;2026

### DRAM per token

**Decoding on a MacBook, 1.6 times as fast as llama.cpp.** To write one token, LFM2.5-8B-A1B reads 1.07&nbsp;GB of its weights. The memory (DRAM) of my MacBook could deliver them in about 5.5&nbsp;ms, but llama.cpp takes 9.3&nbsp;ms. With my patches, it takes 5.8&nbsp;ms. Two changes bring about two thirds of the gain. Small operations join the large matrix products, so the GPU waits less often. And a small table stands in for the output matrix, a fifth of what a token reads; one read of the real matrix then checks eight tokens at once. The rest comes from faster kernels, the programs that run on the GPU, and from a CPU core that stays awake.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark) and (min-width: 1160px)" srcset="assets/how-dark.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/how-dark-narrow.svg">
    <source media="(max-width: 1159px)" srcset="assets/how-light-narrow.svg">
    <img src="assets/how-light.svg" alt="What the patches change in LFM2.5-8B-A1B. First, the GPU waits less: small operations join the large matrix products, so there are 149 instead of 387 waits per token. Second, a token reads less, 0.91 instead of 1.07 GB: a small table stands in for the output matrix, a fifth of what a token reads, and after eight tokens, one read of the real matrix checks them all. The rest of the model is read for every token as before. The time per token falls from 9.3 ms in llama.cpp to 8.2 ms with faster kernels and a CPU core that stays awake, to 6.9 ms with merged operations, and to 5.8 ms with eight tokens in a row: 172 instead of 108 tokens per second, 1.6 times as fast.">
  </picture>
</p>

<sub>The panels are schematic; the times per token are measured. In the bars, gray is about the least time that memory needs, and blue is everything else.</sub>

A second model, MiniCPM5-15B-A2.5B, gains as much. The patches are for these two only. The times are for temperature 0, where the model always picks the most likely token. With sampling, at the settings that the makers of the models recommend, llama-server is still 1.5 to 1.6&nbsp;times as fast. The answers differ slightly from those of llama.cpp because of rounding. Only writing gets faster; reading the prompt takes about as long as before.

[dram-per-token](https://github.com/koshibatRL/dram-per-token) has the patches, all measurements and a profiler. Most of the single ideas were known, and [the report](https://github.com/koshibatRL/dram-per-token/blob/main/docs/report.md#eight-tokens-in-a-row) says where they come from. I have not found this way to check eight tokens at once elsewhere.

### Earlier papers

First author

- [Invertible prediction model for Si₃N₄ wet etching](https://doi.org/10.1109/edtm61175.2025.11041419), EDTM&nbsp;2025
- [Automated recipe creation for single-wafer wet etching](https://doi.org/10.1109/snw63608.2024.10639220), SNW&nbsp;2024

Second author

- [Gaussian process regression vs. a numerical model for Si₃N₄ wet etching](https://doi.org/10.35848/1347-4065/ae4df6), JJAP&nbsp;2026
- [Si₃N₄ wet etching rate prediction with small training data](https://doi.org/10.7567/ssdm.2025.a-3-05), SSDM&nbsp;2025
- [Bayesian neural network from random telegraph noise in 40&nbsp;nm ReRAM](https://doi.org/10.1109/imw61990.2025.11026940), IMW&nbsp;2025

### Side project

[agent-orb](https://github.com/koshibatRL/agent-orb): a sphere for the terminal that ripples when my coding agents work. Each tool call lands on it as a drop, and when an agent finishes or asks a question, the sphere turns to show which one. Its color is that of a silicon nitride film that gets one nanometer thinner with every 1,000 tokens they write.

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/orb-dark.webp">
  <img src="assets/orb-light.webp" width="320" alt="agent-orb, a turning sphere of characters with rings spreading over it">
</picture>
</p>

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/sheep-tall.svg">
  <img src="assets/sheep.svg" width="100%" alt="A sheep crossing a hill path above a lake in New Zealand">
</picture>
<br>
<sub>New Zealand</sub>
</p>

<!-- 最終更新: 2026-12-28 -->
