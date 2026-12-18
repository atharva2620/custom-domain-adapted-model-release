# Model card — Northstar support replies

## What this is
A small instruction-tuned model for answering customer support tickets about Northstar, a made-up B2B project management SaaS app. Built for the Adaptive Intelligence Challenge on Adaption.

- **Weights name:** `adaption_gemma_3_4b_pt_northstar_support_sft_336a543d`
- **Open weights (HF):** https://huggingface.co/atharva2620/adaption_northstar_support_sft
- **Open weights (Kaggle):** https://www.kaggle.com/datasets/atharva2620/adaption-northstar-support-sft
- **Base:** Gemma 3 4B PT (`google/gemma-3-4b-pt`)
- **Training:** Tiny AutoScientist, LoRA SFT on Adaption (job `5e17e7e1-…`)

## What it's for
Show that custom data + Adaption training can make a model follow product facts and support policies better than the generic base model.

## What it's not for
Don't put this in front of real customers as-is.

## Data
- Invented `northstar_support_sft` (1,000 rows), then AutoScientist-augmented to **19,700 rows**
- Each example: support ticket + product context + policy flags → ideal reply
- Includes hard cases (refund pressure, passwords in chat, fake features, security)

## Eval (Adaption AutoScientist win-rate)
| | Wins | Win rate |
|---|---:|---:|
| Base | 27 | 25.8% |
| Adapted | 121 | **74.2%** |
| Ties | 46 | |

Corporate & Business category (platform chart): ~40% base vs ~70% adapted.

## Limits
Synthetic Northstar facts only. Policy rules are demo rules, not a real company's legal policy.

## Reproduce
1. Invent dataset with the Northstar support prompt
2. Run Tiny AutoScientist instruction tuning
3. Compare win rates on Adaption Measure tab
4. Export weights to Hugging Face / Kaggle
