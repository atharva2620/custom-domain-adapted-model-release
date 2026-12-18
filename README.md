# Custom Domain-Adapted Model Release

End-to-end custom model for the **Adaptive Intelligence Challenge** (Adaption × HackCulture): invent domain data, train with AutoScientist, measure lift vs baseline, and release open weights.

## Result

| Model | Wins | Win rate |
|---|---:|---:|
| Base (Gemma 3 4B PT) | 27 | 25.8% |
| Adapted (ours) | 121 | **74.2%** |
| Ties | 46 | — |

Trained with Tiny AutoScientist (LoRA SFT) on ~19.7k adapted rows.

## Open weights

- **Hugging Face:** https://huggingface.co/atharva2620/adaption_northstar_support_sft
- **Kaggle:** https://www.kaggle.com/datasets/atharva2620/adaption-northstar-support-sft

Adapter weights live on HF/Kaggle (not duplicated in this repo).

## What I built

1. Invented a domain dataset on Adaption, then AutoScientist-augmented it (~1k → ~19.7k rows)
2. Inspected patterns in Visualize / Measure
3. Ran Tiny AutoScientist on Gemma 3 4B PT (LoRA SFT)
4. Published open weights + model card on Hugging Face and Kaggle
5. Submitted for evaluation on HackCulture

## Repo layout

- `data/` — seed examples used to bootstrap the Adaption dataset
- `eval/` — held-out examples for local checks
- `docs/` — invent prompt, blueprint notes, results, model card
- `submission/` — HackCulture writeup drafts and status notes
- `exports/` — metadata pointers for the public weight releases

## Challenge track

**Build, Customize & Release Your Model** — Adaptive Intelligence Challenge.
