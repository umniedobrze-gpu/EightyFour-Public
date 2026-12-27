<p align="center">
  <img src="assets/banner.svg" alt="EightyFour — Compute where it counts" width="100%" />
</p>

<p align="center">
  <b>Independent LLM training-cost research.</b><br />
  Our own architecture and our own GPU kernels, for the same loss at far less compute. Every claim in real GPU seconds against the strongest public training stack.
</p>

<p align="center">
  <a href="#where-we-stand">Status</a> &nbsp;·&nbsp;
  <a href="#results">Results</a> &nbsp;·&nbsp;
  <a href="#our-own-kernels">Kernels</a> &nbsp;·&nbsp;
  <a href="#closed-and-what-closed-them">Closed</a> &nbsp;·&nbsp;
  <a href="#whats-next">Roadmap</a> &nbsp;·&nbsp;
  <a href="#how-we-work">Principles</a> &nbsp;·&nbsp;
  <a href="https://eightyfour.pl">eightyfour.pl ↗</a>
</p>

<br />

## The goal

Training a language model is **a bill paid in GPU hours**. EightyFour looks for ways to reach the same loss for much less, and counts every gain against a baseline tuned as hard as the idea.

We started by tuning recipes and optimizers. That road ran out at a ceiling of about 1.4×, so we now build **our own model architecture** and **our own GPU kernels**. Their internals stay private. The numbers don't: everything below is measured on leak-free validation tokens, in real NVIDIA L40S GPU seconds, against the strongest 2026 public training stack and deeper FLOP-matched controls.

Ideas are screened on a **30M-parameter proxy** and confirmed at **124M** and **350M parameters**, on FineWeb-Edu.

> Named for element 84: high specific density, in a very small package.

<br />

## Where we stand

<p align="center">
  <img src="assets/status.svg" alt="1.13× less GPU time at 350M, 1.19× at 124M, −0.202 at 16× overtraining, 2.55× fewer tokens than tuned AdamW at 30M" width="100%" />
</p>

**December 26, 2026. Cheaper at 30M, 124M and 350M, in real GPU seconds.**

A week and 166 training runs in. At **350M**, on the same 1.05B tokens, **EightyFour Arch v3.5** finishes at **2.978** against **3.059** for the public Muon stack: **1.59× fewer tokens and 1.13× less GPU time**, at just 15% of the Chinchilla budget. It also copies text from 512 tokens back far better: **84.9% vs 51.0%**.

Our model still runs 1.41× slower per token than the public stack at 350M. It wins anyway because it needs so many fewer tokens. Closing that speed tax is what we are working on now.

| | Result |
| :-- | :-- |
| **350M, 1.05B tokens** | Arch v3.5 **2.978** vs 3.059: **1.59× fewer tokens, 1.13× less GPU time** than the 2026 public Muon stack |
| **124M, Chinchilla budget** | Arch v3 **3.020** vs 3.126: ~**1.85× fewer tokens, 1.19× less GPU time** (1.25× with fusion pass 4) |
| **30M proxy, 16× overtraining** | Arch v3 **3.234** vs 3.436 for an iso-GPU-time control and 3.387 for a deeper FLOP-matched control |
| **30M proxy, standard budget** | Stack v3: ~**2.55× fewer tokens, 1.98× less GPU time** than tuned AdamW |
| **Own kernels** | Kernel 1 and fusion passes 3 and 4 shipped; kernel 2 rejected at this scale |
| **Noise floor** | Same seed repeats to **0.006** on the proxy. The public Muon stack's 3-seed spread is **0.0003** |
| **Closed** | **31 directions**, many of them our own inventions |
| **Spend** | About **$307** on AWS (4× L40S) plus ~23 Colab compute units |
| **Next** | ⏳ Arch v4.1a at 350M, faster per token, then 1B |

<br />

## Results

<p align="center">
  <img src="assets/head-to-head-350m.svg" alt="350M validation loss: Arch v3.5 2.9781 against 3.0586 for the public Muon stack; Arch v4.0 killed at step 800" width="100%" />
</p>

**350M, head to head.** Same data, seed and schedule for both. Still hot at 839M tokens, Arch v3.5 already matches the public stack's cooled final (3.0586). It runs at 33.8K vs 47.6K tokens/s on an L40S, and still wins 1.13× in GPU seconds, because the public stack would need ~1.59× the tokens to reach 2.978 (power-law fit to its own curve, RMSE 0.0012). Arch v4.0 ran 32% faster than v3.5 but missed its step-800 loss gate (3.3156 vs a 3.310 limit, 0.989× in real dollars), so we stopped it there and saved ~3.8 GPU hours.

<p align="center">
  <img src="assets/copy-probe.svg" alt="Prefix-copying accuracy at 350M: 95.2% vs 78.8% at 32 tokens back, 84.9% vs 51.0% at 512, 25.0% vs 28.1% on key-value recall" width="100%" />
</p>

**Copying from far back.** A deterministic probe asks each model to repeat a span it saw *d* tokens earlier. The gap is largest at 512 tokens back: 84.9% vs 51.0%. Key-value recall is the one place we trail (25.0% vs 28.1%), and we report it as such. The same probe showed why Arch v4.0 failed: its copying at 512 tokens back fell to 14.0%.

<p align="center">
  <img src="assets/growing-multiplier.svg" alt="124M validation loss: Arch v3 3.0197 and Arch v1 3.0720 against 3.1263 for the public Muon stack" width="100%" />
</p>

**124M at Chinchilla.** Arch v3 finishes at **3.0197** against 3.1263: about 1.85× fewer tokens, and 1.19× less GPU time in the raw run (1.25× with fusion pass 4, now shipped). Still hot at 1.27B tokens it was already below the public stack's cooled final. Arch v1 finished at 3.0720, and Arch v2 at 3.0479 with half of v1's parameters.

<p align="center">
  <img src="assets/capacity-floor.svg" alt="16× overtraining: EightyFour Arch v3 3.2341 vs Control A 3.4360 and Control B 3.3866" width="100%" />
</p>

**Breaking the capacity floor.** In deep overtraining a small model stops improving no matter how it's optimized. Control A gets the same GPU time with more tokens; Control B is a deeper model with matched FLOPs. Arch v3 beats Control A by **0.202** nats on 892M fewer tokens, and Control B by **0.153** on 284M fewer tokens. Reaching its loss would take Control B an estimated ~3× the GPU time.

<p align="center">
  <img src="assets/multipliers.svg" alt="Compute multipliers versus tuned AdamW" width="100%" />
</p>

**Past the line.** Each multiplier is read directly off tuned AdamW's measured loss curve (3 seeds), so no scaling-law assumption is needed. The public Muon stack sits right at the ~1.4× optimizer ceiling a 2026 Stanford study found. Our stacks pass it by changing the model, not the optimizer. The GPU-second bars include every overhead, lower throughput and extra memory traffic included.

<p align="center">
  <img src="assets/optimizer-floor.svg" alt="Muon stack lead over tuned AdamW: 0.097 at 1×, 0.068 at 4×, 0.004 at 16× overtraining" width="100%" />
</p>

**Why we stopped tuning optimizers.** The public Muon stack's lead over the best tuned AdamW shrinks from 0.097 to 0.004 nats as training gets longer. At 16× overtraining, Muon, AdamW and our own memory-schedule optimizer all land within 0.005 of the same ~3.46: the model's capacity floor. Breaking it took a different model.

<br />

## Our own kernels

We write our own Triton kernels and GPU fusions. Their internals stay private. What we publish is the gate each one has to pass on a real L40S training run:

1. **More end-to-end tokens per second**
2. **Identical or better loss**
3. **Equal or lower peak memory**
4. **Zero `torch.compile` graph breaks**

| | Result | Verdict |
| :-- | :-- | :-- |
| **Kernel 1** | **+6.6%** training speed (328.6K → 350.4K tokens/s), loss parity to 1.9e-6, zero graph breaks | ✅ **Shipped**, live in every run since Arch v1 |
| **Kernel 2** | **−57%** peak memory (6.59 → 2.83 GB) but **−43%** throughput on L40S | ❌ **Rejected at this scale**, kept for 350M–1B where memory is the wall |
| **Fusion pass 3** | **−2.69 GB** peak memory, 21% fewer GEMM launches, bit-identical weights after three optimizer steps | ✅ **Shipped**, live in new runs |
| **Fusion pass 4** | Per-token speed gap to the public stack **1.56× → 1.48×** at 124M (**1.19× → 1.25×** in real dollars), 1.41× at 350M, zero recompiles | ✅ **Shipped**, live in the 350M run |
| **Low-precision probe** | **1.81×** single-GEMM speed-up (363 vs 201 TFLOPS) in a micro-benchmark | 🔬 **Probe only**, not in training |

<br />

## Closed, and what closed them

A negative result with a clean control tells us where not to spend the next GPU hour, so it gets published like a win.

| # | Direction | What closed it |
| --: | :-- | :-- |
| 01 | **Adaptive MLP routing** · *original bet* | Loses at equal tokens and at equal GPU time on both seeds. Amdahl caps it near 1.25×. |
| 02 | **Hybrid linear attention at 2K** · *original bet* | Slower to train (96K vs 133K tokens/s). Attention is only 9% of step time. Kept as a long-context option. |
| 03 | **Persistent Delta Memory** · *original bet* | Needed 1.2× *more* exposures than the plain model to learn a fact. 0 of 192 writes landed on fact tokens. |
| 04 | **Cooldown-teacher distillation** · *original bet* | 0.24 nats worse on both seeds and 2.5× slower. |
| 05 | **Ensembles and variance reduction** | −0.08 nats for 2× compute, against about −0.6 for 2× tokens. |
| 06 | **Data selection judged on loss** | Documents learn almost uniformly; needs a downstream eval first. |
| 07 | **Smaller or larger batches** | 4× smaller: +0.023. 2× larger: +0.37. |
| 08 | **Shorter learning-rate cooldown** | 5% of steps: +0.041. 10%: +0.019. |
| 09 | **Higher learning rate through QK-norm** | Stops the attention collapse, but every higher rate lands worse. |
| 10 | **ReLU², untied head, logit bias** | +0.02, +0.066 and +0.007. None survives the noise floor. |
| 11 | **nGPT, the normalized transformer** | Best 3.967 vs 3.885 for tuned AdamW, while running 31% slower. |
| 12 | **Muon's edge growing with length** | It shrinks instead: flat at first, then gone at 16× overtraining. |
| 13 | **Muon weight decay** | No measurable effect at this scale. |
| 14 | ~~**"Muon learns rare tokens"**~~ · *retracted* | An iso-loss control gave the same profile as simply training AdamW longer. |
| 15 | **Spectral weight jumps** · *original bet* | Every jump size raises the loss. |
| 16 | **Unigram logit-bias init** | Inside the noise, at 39% lower throughput. |
| 17 | **Embedding without weight decay** | +0.007. Noise. |
| 18 | **Muon variants, optimizer switching** | Muon+ and Muon-VS stay inside the noise. Switching away from Muon at cooldown costs +0.023 to +0.057. |
| 19 | **Spectral denoising, sphere constraints** · *original bet* | Suppressing small singular modes hurts (+0.016). Norm-sphere variants lose up to +0.144. |
| 20 | **Credit rotation (OCCR)** · *original bet* | Passed its math gate, then degraded training: +0.061 to +0.216. |
| 21 | **Functional-drift transport for Muon** · *original bet* | Predicts the drift well, but every training variant loses +0.015 to +0.028 and runs 11% slower. |
| 22 | **Sparse high-capacity routing, v1** · *original bet* | Trailed our dense architecture at 4× and 8× overtraining. Replaced by Arch v2. |
| 23 | **Kernel 2 for speed at 30M–124M** · *kernel* | −57% memory but −43% throughput on L40S. Fails the gate at this scale. |
| 24 | **A wider, coarser variant at 30M** · *original bet* | Failed its 4× overtraining gate: +0.008 behind Arch v2 at the same wall-clock. |
| 25 | **Dual-stream residuals at small width** | −0.016 alone but 22% slower; on top of our stack +0.003 and 16% slower. Deferred to 350M–1B. |
| 26 | **Auxiliary self-distillation head** | −0.005, inside the noise, at 6.5% lower throughput. Deferred to 700M and up. |
| 27 | **Full-width variant of our next design** · *original bet* | Tied the compact version while running 9% slower with more memory. |
| 28 | **Aggressive depth thinning at 30M** · *original bet* | +11% throughput but +0.050 loss: too shallow to learn copying. Gentler thinning stays open at 124M+. |
| 29 | **Trainable quadratic MLP activation** | +0.0016 worse at +0.16% speed. Fails both gates. |
| 30 | **Variance reduction in the optimizer** | +0.0015 worse, with twice the optimizer state memory. |
| 31 | **Four micro-tweaks** · *original bet* | All neutral or negative in real dollars. Closed together. |

<br />

## Where it started

<p align="center">
  <img src="assets/architecture.svg" alt="Four configurations of the 12-layer decoder" width="100%" />
</p>

Our first architecture bets: a fixed-budget adaptive MLP and a linear-attention hybrid, each changing the same 12-layer decoder in one controlled way. Both were tested and closed. Our current architecture, **EightyFour Arch v0–v2**, is proprietary and not shown.

| Stage | Experiment | What changes | Status |
| :-- | :-- | :-- | :-- |
| **0** | **EXP-00 · Baseline** | RoPE, RMSNorm, SwiGLU, native Flash attention | ✅ Groundwork |
| **1** | **EXP-01a · Adaptive MLP** | Every MLP processes a fixed 50% of tokens chosen by a learned router | ❌ Closed |
| **2** | **EXP-02a · 3:1 Hybrid** | 9 of 12 attention layers replaced by Gated DeltaNet (constant-size state) | ❌ Closed at 2K · long context only |
| **2** | **EXP-02b · Hybrid + Adaptive** | Both ideas in one model | ❌ Closed |

### Long context

<p align="center">
  <img src="assets/decode-state.svg" alt="Decode state: 1,152 MB vs 288.9 MB at 32K context" width="100%" />
</p>

The hybrid keeps a full attention cache in only 3 of its 12 layers, so its decode state is **4.0× smaller at 32K** (288.9 vs 1,152 MB per sequence). Measured training throughput: 2.2× slower at 2K context, 1.25× faster at 32K. Closed as a training-cost lever, kept for long context.

<br />

## What's next

<p align="center">
  <img src="assets/roadmap.svg" alt="Roadmap" width="100%" />
</p>

**Same quality, faster per token.** Tokens became dollars: we now win in real GPU seconds at 30M, 124M and 350M. At 350M our model still runs 1.41× slower per token than the public stack, and that tax is the next target.

- **Arch v4.1a at 350M.** Running now at 41.2K tokens/s. It must reach 3.265 or better at step 800 (1.10× in real dollars) to keep going, then a cooled verdict against 3.0586 (public stack) and 2.9781 (Arch v3.5).
- **Next design at 124M–350M.** The 30M winner: −0.015 nats and +5% in real dollars.
- **Long context.** 16K–64K training, with a dedicated kernel once we open it.
- **Scale.** Take the 350M winner and the verified kernels to 1B.

<br />

## How we work

| | |
| :-- | :-- |
| **Pure PyTorch** | No heavy training frameworks. Every step from data to gradient is readable. |
| **bf16 + compile** | Mixed precision and graph compilation on by default, with no needless CPU–GPU syncs. |
| **Own kernels, gated** | Custom Triton kernels ship only if they speed up real training, keep the loss identical, and add no memory or graph breaks. |
| **Screen, then confirm** | Ideas must beat the noise floor on the 30M proxy before they earn a 124M run. |
| **Strongest baseline** | Every claim faces the best public training stack and deeper FLOP-matched controls, in real GPU seconds. |
| **Frozen verdicts** | Decision margins are fixed before the runs. Negative results and retractions get published too. |

<br />

<details>
<summary><b>Groundwork: days 1–2</b></summary>
<br />

How we got here. First we fixed our own baseline at 124M: a warmup-stable-decay schedule and a properly tuned learning rate were worth about **1.5×** on their own (validation loss 4.566 → 4.064 at the same 251.7M tokens). Then we screened known techniques one variable at a time on the 30M proxy. The public Muon stack, Muon with split Q/K/V orthogonalisation and QK-norm, came out of this round at **1.46× fewer steps and 1.37× less GPU time** than tuned AdamW on 3 seeds.

<p align="center">
  <img src="assets/screening.svg" alt="Screening: change in final validation loss versus tuned AdamW for 24 single-variable changes" width="100%" />
</p>

<p align="center">
  <img src="assets/baseline-curve.svg" alt="124M AdamW baseline curve" width="100%" />
</p>

<p align="center">
  <img src="assets/entropy.svg" alt="Attention entropy collapse at 2× the optimal learning rate" width="100%" />
</p>

| Finding | Evidence |
| :-- | :-- |
| **The stability wall is attention entropy collapse** | At 2× the optimal learning rate every head locks onto one token, logits grow ~100× and the loss stalls. |
| **Learning is broad** | Every large group of tokens improves at a similar rate, so ideas that decide per token act on noise. |
| **Training variance is small** | A 2-model ensemble gives −0.08 nats for 2× compute; 2× tokens gives about −0.6. |
| **Contamination doesn't bias comparisons** | Clean-token eval: −0.0943 on all tokens vs −0.0933 on clean ones. |
| **Hardware doesn't change the answer** | The same config gives 3.8852 on an A100 and 3.8848 on an L40S. |

</details>

<details>
<summary><b>Archive: Validation v1</b></summary>
<br />

Our first protocol run, on the old recipe: the dense baseline against the fixed-budget adaptive MLP, paired seeds 42 and 1337, and a full 10M-token eval. The adaptive MLP was 14.9% faster but lost at equal tokens and, more narrowly, at equal GPU time on both seeds.

<p align="center">
  <img src="assets/loss.svg" alt="Validation v1 training loss over the final 40% of GPU time" width="100%" />
</p>

<p align="center">
  <img src="assets/final-loss.svg" alt="Validation v1 final validation loss per seed" width="100%" />
</p>

| Variant | Steps | Tokens | Seed 42 | Seed 1337 | Mean | vs baseline |
| :-- | --: | --: | --: | --: | --: | --: |
| EXP-00 · Baseline | 480 | 251.7M | 4.5988 | 4.5340 | **4.5664** | — |
| EXP-01a · same tokens | 480 | 251.7M | 4.9503 | 4.9173 | **4.9338** | +0.367 |
| EXP-01a · same GPU time | 545 | 285.7M | 4.6205 | 4.5724 | **4.5965** | +0.030 |

</details>

<br />

<p align="center">
  <img src="assets/lockup.svg" alt="EightyFour" height="36" /><br />
  <sub>Independent LLM research · 2026 · <a href="https://eightyfour.pl">eightyfour.pl</a> · <a href="https://x.com/EightyFourAI">@EightyFourAI</a> · <a href="mailto:contact@eightyfour.pl">contact@eightyfour.pl</a></sub>
</p>
