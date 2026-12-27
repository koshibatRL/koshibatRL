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

Runs Llama 3.1 70B in FP16 on one 16&nbsp;GB V100. The full weights stay in CPU memory. The CPU computes the largest input channels exactly, and the GPU covers the rest with a low-rank approximation. Decode throughput is 3.8× that of llama.cpp and 23× that of Hugging Face Accelerate offload. The first token takes longer than with llama.cpp, 44&nbsp;s against 21&nbsp;s for a 128-token prompt.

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

What DRAM does while a MacBook runs a language model. I count the bytes that DRAM delivers, take bandwidth away to see what slows down, and time pairs of reads to find out which addresses share a bank or a row.

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark) and (min-width: 601px)" srcset="assets/dram-dark.gif">
  <source media="(prefers-color-scheme: dark)" srcset="assets/dram-dark-narrow.gif">
  <source media="(max-width: 600px)" srcset="assets/dram-light-narrow.gif">
  <img src="assets/dram-light.gif" width="760" alt="One answer of 64 tokens from Qwen2.5-3B, generated in four ways, with the bandwidth at which the GPU reads DRAM. With 8-bit weights, drafts cut the reads from 214 to 119 GB and the time from 1.24 to 0.93 s. With 4-bit weights, they cut the reads from 113 to 69 GB, but the time grows from 0.71 to 0.82 s.">
</picture>
<br>
<sub>Qwen2.5-3B on an M2 Pro. Drafts are tokens that a smaller model guesses and the large one checks together.</sub>
</p>

One token at a time, Qwen2.5-3B reads 1.89 times fewer bytes at 4 bits per weight than at 8, and is 1.73 times faster. Speculative decoding also saves bytes, but here it pays off only at 8 bits. At 4 bits, DRAM is not what the checks wait for.

Larger models in llama.cpp wait for more than DRAM, too. My patches merge many small steps of the GPU, and read less memory. LFM2.5-8B writes 1.59 times and MiniCPM5-15B 1.64 times as fast as in llama.cpp, with about 30% less energy per token. That holds in my test program, which always takes the most likely token.

Banks and rows can be mapped without root. A 16&nbsp;KB page opens rows in 64 of 256 banks, and the three pages next to it use the same rows. A better read order would save little: seven real loads need at most 1.9% of the computer’s power more than a loop with the read pattern of llama.cpp.

[dram-per-token](https://github.com/koshibatRL/dram-per-token), with a profiler for MLX code. Everything was measured on one M2&nbsp;Pro.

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

<!-- 最終更新: 2026-12-27 -->
