# HackCulture submission draft

## Title
Northstar Support Specialist — custom support-reply model on Adaption

## Short description
I built a custom SaaS support-reply model end to end on Adaption.

I invented a Northstar support dataset (tickets + product context + policy flags → good replies), checked patterns in Visualize/Measure, then ran Tiny AutoScientist (Gemma 3 4B, LoRA). AutoScientist also expanded the data to ~19.7k rows before training.

On Adaption’s win-rate eval, the adapted model beat the base model clearly: **74.2% vs 25.8%** (121 vs 27 wins, 46 ties).

## What I used
- Invent a Dataset → `northstar_support_sft` (1,000 rows)
- Visualize / Measure insights
- AutoScientist Tiny → model `adaption_gemma_3_4b_pt_northstar_support_sft_336a543d`
- Augmented training set: 19,700 rows
- Weights export → Hugging Face + Kaggle (links below)

## Results
| | Win rate |
|---|---|
| Base Gemma 3 4B | 25.8% |
| Adapted model | **74.2%** |

## Links
- Adaption dataset (augmented): `384e87a4-68e7-4583-a51e-f70af42349c1`
- Hugging Face (open weights): https://huggingface.co/atharva2620/adaption_northstar_support_sft
- Kaggle: https://www.kaggle.com/datasets/atharva2620/adaption-northstar-support-sft
- Repo/docs: local project `adaptive-intelligence-challenge`
