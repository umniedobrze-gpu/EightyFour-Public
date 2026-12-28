<p align="center">
  <img src="assets/banner.svg" alt="EightyFour — Stop paying for wasted compute" width="100%" />
</p>

<p align="center">
  <b>Independent LLM training-cost research.</b><br />
  Our own architecture and our own GPU kernels, for the same loss at far less compute. Every claim in real GPU seconds against the strongest public training stack.
</p>

<p align="center">
  <a href="#where-we-stand">Status</a> &nbsp;·&nbsp;
  <a href="#results">Results</a> &nbsp;·&nbsp;
  <a href="#blackwell">Blackwell</a> &nbsp;·&nbsp;
  <a href="#our-own-kernels">Kernels</a> &nbsp;·&nbsp;
  <a href="#closed-and-what-closed-them">Closed</a> &nbsp;·&nbsp;
  <a href="#whats-next">Roadmap</a> &nbsp;·&nbsp;
  <a href="#how-we-work">Principles</a> &nbsp;·&nbsp;
  <a href="https://eightyfour.pl">eightyfour.pl ↗</a>
</p>

<br />

## The goal

Training a language model is **a bill paid in GPU hours**. EightyFour looks for ways to reach the same loss for much less, and counts every gain against a baseline tuned as hard as the idea.

We started by tuning recipes and optimizers. That road ran out at a ceiling of about 1.4×, so we now build **our own model architecture** and **our own GPU kernels**. Their internals stay private. The numbers don't: everything below is measured on leak-free validation tokens, in real GPU seconds on NVIDIA L40S and Blackwell, against the strongest 2026 public training stack and deeper FLOP-matched controls.

Ideas are screened on a **30M-parameter proxy** and confirmed at **124M**, **350M** and **1.7B parameters**, on FineWeb-Edu.

> Named for element 84: high specific density, in a very small package.

<br />

## Where we stand

<p align="center">
  <img src="assets/status.svg" alt="1.31× less GPU time at 1.7B, 1.38× at 350M on Blackwell, 1.19× at 124M, −0.202 at 16× overtraining at 30M" width="100%" />
</p>

**December 28, 2026. Cheaper at 30M, 124M, 350M and 1.7B, in real GPU seconds. 4 of 4 scales won.**

182 training runs in. At **1.7B**, on one NVIDIA RTX PRO 6000 Blackwell and the same 1.05B tokens, **EightyFour Arch v5.2b** finishes at **2.893** against **2.908** for the 1.75B public Muon stack. It does it in **9.7 h instead of 11.8 h**, at 29.9K vs 24.6K tokens/s and with 25% fewer active parameters: **1.31× less GPU time**, at just 3% of the Chinchilla budget. LAMBADA perplexity drops from 74.3 to **60.7**, and key-value recall rises from 23.4% to **37.5%**.

It does not win everywhere. Copying a span from 1,024 tokens back trails, **10.7% vs 44.1%**, and the 4-task zero-shot average is 50.3% vs 50.8%, inside the noise of that eval. Long-range copying is the next target.

At **350M**, Arch v5.0 reached **2.985** vs 3.059 (1.31× less GPU time on L40S, **1.38×** on Blackwell), and Arch v5.2b matched it at 2.984.

| | Result |
| :-- | :-- |
| **1.7B, 1.05B tokens** | Arch v5.2b **2.893** vs 2.908: **1.31× less GPU time**, 9.7 h vs 11.8 h on Blackwell, 25% fewer active parameters |
| **350M, 1.05B tokens** | Arch v5.0 **2.985** vs 3.059: **1.52× fewer tokens, 1.31× less GPU time** than the 2026 public Muon stack (**1.38×** on Blackwell) |
| **Blackwell** | Ported with zero fixes: **2.12×** faster than L40S at 350M; at 1.7B **29.9K vs 24.6K** tokens/s over the full run |
| **124M, Chinchilla budget** | Arch v3 **3.020** vs 3.126: ~**1.85× fewer tokens, 1.19× less GPU time** (1.25× with fusion pass 4) |
| **30M proxy, 16× overtraining** | Arch v3 **3.234** vs 3.436 for an iso-GPU-time control and 3.387 for a deeper FLOP-matched control |
| **30M proxy, standard budget** | Stack v3: ~**2.55× fewer tokens, 1.98× less GPU time** than tuned AdamW |
| **Own kernels** | Kernels 1 and 3 and fusion passes 3 and 4 shipped, all verified on Blackwell; kernel 2 rejected at this scale |
| **Noise floor** | Same seed repeats to **0.006** on the proxy. The public Muon stack's 3-seed spread is **0.0003** |
| **Closed** | **38 directions**: public recipes written up in full, our own variants as results only |
| **Spend** | About **$307** on AWS (L40S, logged through Dec 25) plus ~23 Colab compute units |
| **Next** | ⏳ Long-range recall at 1.7B, screened at 124M first |

<br />

## Results

<p align="center">
  <img src="assets/head-to-head-17b.svg" alt="1.7B validation loss on Blackwell: Arch v5.2b 2.8930 against 2.9082 for the 1.75B public Muon stack" width="100%" />
</p>

**1.7B, head to head on Blackwell.** Same data, seed, schedule and optimizer settings for both, pure BF16, full 10M-token validation. Arch v5.2b leads at every checkpoint and finishes 0.015 nats ahead, while running 21.7% faster: 1.08× fewer tokens and **1.31× less GPU time**.

| Same checkpoints | Arch v5.2b · 1.7B | Public stack · 1.75B |
| :-- | --: | --: |
| LAMBADA perplexity (lower is better) | **60.7** | 74.3 |
| PIQA | **64.6%** | 63.9% |
| HellaSwag | **35.4%** | 35.2% |
| ARC-Easy | 49.9% | **51.6%** |
| WinoGrande | 51.2% | **52.3%** |
| 16-pair key-value recall | **37.5%** | 23.4% |
| Copying at 32 / 128 tokens back | **87.5% / 79.8%** | 75.7% / 75.2% |
| Copying at 512 / 1,024 tokens back | 57.0% / 10.7% | **67.5% / 44.1%** |

<p align="center">
  <img src="assets/head-to-head-350m.svg" alt="350M validation loss: Arch v5.0 2.9851 and Arch v3.5 2.9781 against 3.0586 for the public Muon stack" width="100%" />
</p>

**350M, head to head.** Same data, seed and schedule for all three. Arch v3.5 still holds the lowest loss (2.9781), but Arch v5.0 gets within 0.007 nats of it while running 1.21× faster per token (41.0K vs 33.8K tokens/s on an L40S). That turns 1.13× into **1.31×** in GPU seconds: the public stack would need ~1.52× the tokens to reach 2.985 (power-law fit to its own curve).

<p align="center">
  <img src="assets/copy-probe.svg" alt="Prefix-copying accuracy at 350M: 96.7% vs 78.8% at 32 tokens back, 85.9% vs 51.0% at 512, 51.6% vs 28.1% on key-value recall" width="100%" />
</p>

**Copying from far back.** A deterministic probe asks each model to repeat a span it saw *d* tokens earlier, plus 16-pair key-value recall. Arch v5.0 leads everywhere: 85.9% vs 51.0% at 512 tokens back, 2.3× at 1,024. Key-value recall, where Arch v3.5 trailed (25.0% vs 28.1%), is now 1.8× the public stack. Best single runs so far: Arch v4.1a copies 90.7% at 512 tokens and 60.5% at 1,024; Arch v5b recalls 60.9% of pairs.

<p align="center">
  <img src="assets/generations-350m.svg" alt="350M less GPU time than the public stack: Arch v3.5 1.135x, v4.1a 1.137x, v4.1b 1.208x, v5b 1.269x, v5.0 1.314x, v5.0 on Blackwell 1.381x" width="100%" />
</p>

**350M, generation by generation.** Each step bought speed or tokens: 1.13× → 1.31× in two days on L40S. Long-range copying dipped once on the way (Arch v4.1b, 8.3% at 1,024 tokens back); Arch v5.0 leads the public stack at every distance. The same model reaches 1.38× at the speed measured on Blackwell, with both stacks timed on that card.

**Killed at the gate.** Every 350M run has a hard loss gate at step 800 and a 12-second recall probe, and a run that fails either stops there, even when it is faster or ahead on loss per dollar. This wave the gates stopped six internal variants and saved about $52 of GPU time.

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

## Blackwell

<p align="center">
  <img src="assets/blackwell.svg" alt="Blackwell: 410 TFLOPS BF16, 766 TFLOPS FP8, kernels ported with zero fixes, 1.7B verdict 2.893 vs 2.908 at 29.9K vs 24.6K tokens per second" width="100%" />
</p>

**Same code, new silicon.** We moved the whole stack to an AWS g7e.2xlarge: one NVIDIA RTX PRO 6000 Blackwell with 96 GB of GDDR7. Nothing was rewritten. Our own Triton kernels passed FP32 parity and full-graph compilation on the first try, with zero graph breaks. The verification took 18 minutes and cost about $1.

<p align="center">
  <img src="assets/blackwell-throughput.svg" alt="Tokens per second: public stack 47.6K to 95.9K and EightyFour 41.0K to 86.9K at 350M from L40S to Blackwell; at 1.7B 29.9K vs 24.6K over the full run" width="100%" />
</p>

**Tokens per second, one GPU.** At 350M our model gains 2.12× from the new card, the public stack 2.02×, so the per-token gap shrinks from 1.16× to 1.10× and the real-dollar win grows from 1.31× to **1.38×**. At 1.7B, over the whole 1.05B-token run, ours averaged **29.9K vs 24.6K** tokens/s in slightly less memory (70.3 vs 70.6 GB): faster per token before any token efficiency counts.

| On Blackwell so far | |
| :-- | :-- |
| **1.7B · Arch v5.2b, cooled** | **2.893** vs 2.908, 9.7 h vs 11.8 h: **1.31×** less GPU time |
| **350M · Arch v5.2b, cooled** | **2.984** vs 3.059, ties Arch v5.0 at **1.38×** |
| **Internal variants #37 and #38** | Behind Arch v5.0 at step 800, killed at the gate, ~$7 each |
| **Utilisation** | **44.5% MFU** at 350M, 51.8% at 1.7B |
| **Kernel 3, after 800 trained steps** | Loss with vs without the fused kernel: **3.5e-5** nats apart |
| **FP8 training gate** | MXFP8 is not supported on sm_120 yet, so every run is pure BF16 |

<br />

## Our own kernels

We write our own Triton kernels and GPU fusions. Their internals stay private. What we publish is the gate each one has to pass on a real training run:

1. **More end-to-end tokens per second**
2. **Identical or better loss**
3. **Equal or lower peak memory**
4. **Zero `torch.compile` graph breaks**

| | Result | Verdict |
| :-- | :-- | :-- |
| **Kernel 1** | **+6.6%** training speed (328.6K → 350.4K tokens/s), loss parity to 1.9e-6, zero graph breaks | ✅ **Shipped**, live in every run since Arch v1 |
| **Kernel 2** | **−57%** peak memory (6.59 → 2.83 GB) but **−43%** throughput on L40S | ❌ **Rejected at this scale**, kept for 350M–1B where memory is the wall |
| **Fusion pass 3** | **−2.69 GB** peak memory, 21% fewer GEMM launches, bit-identical weights after three optimizer steps | ✅ **Shipped**, live in new runs |
| **Fusion pass 4** | Per-token speed gap to the public stack **1.56× → 1.48×** at 124M (**1.19× → 1.25×** in real dollars), 1.41× at 350M, zero recompiles | ✅ **Shipped**, live in every 350M run |
| **Kernel 3** | **+5.6%** at 350M (45.0K → 47.6K tokens/s), **−1.60 GB** peak memory, step-0 loss parity 1.8e-5, zero graph breaks | ✅ **Shipped**, recovers 75% of our largest speed bottleneck with no loss of copying |
| **Blackwell port** | Kernels 1 and 3 pass FP32 parity (≤ 5.7e-6) and full-graph compile on sm_120, FlashAttention with GQA passes | ✅ **Verified**, zero fixes needed |
| **Low precision** | FP8 GEMM **1.81×** over BF16 on L40S, **1.87×** on Blackwell (766 vs 410 TFLOPS), micro-benchmarks only | 🔬 **Probe only**, not in training until it passes the gate |

<br />

## Closed, and what closed them

A negative result with a clean control tells us where not to spend the next GPU hour, so it gets published like a win. Public recipes are written up in full. Variants of our own architecture are listed by result only: loss, speed, cost and verdict.

| # | Direction | What closed it |
| --: | :-- | :-- |
| 01 | **Adaptive MLP routing** · *original bet* | Loses at equal tokens and at equal GPU time on both seeds. Amdahl caps it near 1.25×. |
| 02 | **Hybrid linear attention at 2K** · *original bet* | Slower to train (96K vs 133K tokens/s). Attention is only 9% of step time. Kept as a long-context option. |
| 03 | **Persistent Delta Memory** · *original bet* | Needed 1.2× *more* exposures than the plain model to learn a fact. |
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
| 22 | **Internal variant #22** | Behind our dense design at 4× and 8× overtraining, and slower. Killed early. |
| 23 | **Kernel 2 for speed at 30M–124M** · *kernel* | −57% memory but −43% throughput on L40S. Fails the gate at this scale. |
| 24 | **Internal variant #24** · 30M | +0.008 behind Arch v2 at equal wall clock on its 4× overtraining gate. Killed early. |
| 25 | **Dual-stream residuals at small width** | −0.016 alone but 22% slower; on top of our stack +0.003 and 16% slower. Deferred to 350M–1B. |
| 26 | **Auxiliary self-distillation head** | −0.005, inside the noise, at 6.5% lower throughput. Deferred to 700M and up. |
| 27 | **Internal variant #27** | Tied the incumbent at 9% lower throughput and more memory. Net negative in dollars. |
| 28 | **Internal variant #28** · 30M | +11% throughput, but +0.050 val loss and a failed recall gate. Net negative in dollars. |
| 29 | **Trainable quadratic MLP activation** | +0.0016 worse at +0.16% speed. Fails both gates. |
| 30 | **Variance reduction in the optimizer** | +0.0015 worse, with twice the optimizer state memory. |
| 31 | **Internal variants #31**, four small changes | All neutral or negative in real dollars. Closed together. |
| 32 | **Internal variant #32** · 350M | +32% throughput per token, but 3.3156 at a 3.310 gate and a failed recall gate. |
| 33 | **Internal variant #33** · 350M | +8.8% throughput and +5.6% in dollars on loss alone, but a failed recall gate. Stopped at step 1,200. |
| 34 | **Internal variant #34** · 350M | +4.5% in dollars on loss, failed the recall gate. Kernel 3 got the speed with no loss instead. |
| 35 | **Internal variant #35** · 350M | 0.76× the FLOPs and faster per token than the public stack, but 3.337 at a 3.335 gate and a failed recall gate. |
| 36 | **Internal variants #36**, two arms · 350M | 0.977× and 0.972× in dollars at step 800, below break-even. |
| 37 | **Internal variant #37** · 350M | +0.0056 behind Arch v5.0 at step 800, 3.4% slower. Killed at the gate. |
| 38 | **Internal variant #38** · 350M | +0.0107 behind Arch v5.0 at step 800. Killed at the gate, ~$7 saved. |

<br />

## Where it started

<p align="center">
  <img src="assets/architecture.svg" alt="Four configurations of the 12-layer decoder" width="100%" />
</p>

Our first architecture bets: a fixed-budget adaptive MLP and a linear-attention hybrid, each changing the same 12-layer decoder in one controlled way. Both were tested and closed. Our current architecture, **EightyFour Arch v0–v5**, is proprietary and not shown.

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

**Long memory at 1.7B.** Four scales, four wins in real GPU seconds. The one place the 1.7B model clearly trails is copying from far back: 10.7% vs 44.1% at 1,024 tokens. The next design targets that without giving up the speed.

- **124M probes.** Running now: screening fixes for long-range copying on the cheap scale first.
- **1.7B head-to-head, round two.** Queued: the winning probe against the same 2.908 anchor.
- **FP8 training.** Planned once the software stack supports it on sm_120; only through the four-point gate.
- **Long context.** 16K–64K training, with a dedicated kernel once we open it.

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
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/lockup-dark.svg" />
    <img src="assets/lockup.svg" alt="EightyFour" height="36" />
  </picture><br />
  <sub>Independent LLM research · 2026 · <a href="https://eightyfour.pl">eightyfour.pl</a> · <a href="https://x.com/EightyFourAI">@EightyFourAI</a> · <a href="mailto:contact@eightyfour.pl">contact@eightyfour.pl</a></sub>
</p>
