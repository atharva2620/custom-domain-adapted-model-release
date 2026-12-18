# Results — Northstar support model

## Model
- Name: `adaption_gemma_3_4b_pt_northstar_support_sft_336a543d`
- Base: Gemma 3 4B PT
- Method: Tiny AutoScientist, Instruction Tuning (LoRA)
- Platform: Adaption

## Data
- Invent: `northstar_support_sft` — 1,000 rows
- After AutoScientist augmentation: `northstar_support_sft (augmented)` — 19,700 rows
- Dataset id (augmented): `384e87a4-68e7-4583-a51e-f70af42349c1`
- Finetune job id: `5e17e7e1-5fbe-4b87-987d-fca8c4cde240`
- Experiment id: `336a543d-dca2-4284-9edb-5b3e27732272`

## Win rates (Adaption judge on dataset)
| Model | Wins | Win rate |
|---|---:|---:|
| Base | 27 | 25.8% |
| Adapted (ours) | 121 | **74.2%** |
| Ties | 46 | — |

Corporate & Business category (UI): base ~40% vs adapted ~70%

## Takeaway
Clear lift over the same base model on the support-reply task after Adaption Invent → augment → AutoScientist.
