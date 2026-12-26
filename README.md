# MoMC: Media over MeshCore

Research on learned image compression at ultra-low bitrates, with MeshCore LoRa mesh networks as the target channel.
The starting point is SODEC (single-step diffusion image compression): https://arxiv.org/abs/2508.04979

## Research question

How few bytes can a generative decoder need per image under a hard packet budget, and how does quality degrade when packets are lost?

## Targets

- **Packet:** a MeshCore packet carries at most 184 bytes of payload.
- **Chunk:** about 1 KB per chunk. At SODEC's operating point (0.0314 bpp on 512x512 DIV2K-Val images) a 512x512 chunk needs about 1,030 bytes, roughly 6 packets.
- **Large images:** split into chunks. Each chunk is decoded with decoder-side context: the decoder sees neighbors that are already decoded, so borders stay seamless and no extra bits are sent. This forces a decode order, and lost packets in one chunk can affect the chunks that depend on it.
- **Evaluation budgets:** several byte budgets around 1 KB per 512x512 chunk (for example 0.5, 1, and 2 KB).

## Layout

- `momc/codec/`      Learned codec: VAE, fidelity guidance, diffusion, transform
- `momc/transport/`  Packetization for MeshCore: split, send, reassemble, handle loss
- `momc/training/`   Training stages
- `momc/eval/`       Rate, quality, and speed measurements
- `momc/data/`       Dataset loaders and preprocessing
- `configs/`         Training and evaluation configs
- `scripts/`         Entry points (data prep, train, eval)
- `tests/`           Per-component tests
- `docs/`            Notes and decisions
- `data/`            Local data directory (not tracked by git)

## Datasets

- Training: LSDIR (random 512x512 patches)
- Evaluation: Kodak, DIV2K-Val, CLIC2020 (center-cropped to 512x512)

## Evaluation

Every experiment uses the same datasets, byte budgets, and metrics, and is compared against the SODEC baseline.

- Fidelity: PSNR, MS-SSIM
- Perceptual similarity: LPIPS, DISTS
- Realism: NIQE, CLIPIQA (and FID/KID where the sample size allows)
- Seams: a border-consistency measure between neighboring chunks
- Cost: bytes per chunk, encode time, decode time

## Roadmap

Status: [x] done, [ ] to do.

### 0. Data and evaluation protocol
- [ ] Training data pipeline (random 512x512 crops)
- [ ] Fixed evaluation sets and metrics, shared by all experiments

### 1. Baseline: SODEC
Component-level plan: `docs/sodec-roadmap.md`.
- [ ] VAE compression module, quantization, entropy coding
- [ ] Fidelity decoder, transformation module, one-step diffusion path, fidelity guidance
- [ ] Training stages (VAE, warm-up, joint with rate annealing)
- [ ] Baseline numbers at ~1 KB per 512x512 chunk

### 2. Chunking with decoder-side context
- [ ] Condition the decoder on already-decoded neighbor content
- [ ] Choose a decode order and a fallback for a chunk whose neighbors are missing
- [ ] Train with random context dropout so decoding still works without neighbors
- [ ] Measure seams and compare with independent chunks

### 3. Prompted upscaling
Send the image at lower resolution; the receiver's upscaler is conditioned on information chosen for this specific image.
- [ ] Choose the per-image conditioning (short text, small quantized embedding, other)
- [ ] Sender-side optimization of the conditioning for this image
- [ ] Compare against no conditioning at equal bytes

### 4. Feedback (closed-loop encoding)
The sender decodes its own output, measures the difference from the original, then adjusts the data or sends a correction for a second diffusion step.
- [ ] Check that decoding is reproducible between sender and receiver
- [ ] Sender-side refinement of the latents
- [ ] Correction data for a second step
- [ ] Measure the gain per extra byte

### 5. MoE in the VAE
- [ ] Define what the experts specialize in (content type, bitrate, region)
- [ ] Measure routing cost and quality gain at ~1 KB

### 6. Transport and over the air
- [ ] Split the bitstream into packets with a small header, reassemble, detect loss
- [ ] Simulate loss, duplication, and reordering
- [ ] Test on real MeshCore hardware: airtime, end-to-end time, received quality

## References

- SODEC: https://arxiv.org/abs/2508.04979
- SODEC code: https://github.com/zhengchen1999/SODEC
- PerCo: https://arxiv.org/abs/2310.10325
- PerCo (SD): https://arxiv.org/abs/2409.20255
- Instance-adaptive compression: https://arxiv.org/abs/2101.08687
- MixCompress: https://arxiv.org/abs/2607.14334
- HiFiC: https://arxiv.org/abs/2006.09965
