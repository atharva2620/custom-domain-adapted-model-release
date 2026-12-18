---
base_model: google/gemma-3-4b-pt
library_name: peft
license: other
language:
  - en
tags:
  - lora
  - peft
  - adapter
  - adaption
  - autoscientist
---

# adaption_northstar_support_sft

## Model Training

A LORA adapter for `google/gemma-3-4b-pt`. This model was trained with SFT using [Adaption](https://adaptionlabs.ai)'s AutoScientist on the northstar_support_sft dataset.


![Training metrics](training-metrics.png)

### Precision

This adapter was trained in BF16 mixed precision. The trainable LoRA weights are kept as FP32 master weights, so the adapter is saved directly from those master weights as full-precision FP32 (float32) tensors (no quantization).

### AutoScientist Config

```json
{
  "job_id": "5e17e7e1-5fbe-4b87-987d-fca8c4cde240",
  "training_experiment_id": "336a543d-dca2-4284-9edb-5b3e27732272",
  "original_model_name": "google/gemma-3-4b-pt",
  "trained_model_name": "adaption_northstar_support_sft",
  "training_method": "sft",
  "training_type": "lora",
  "data_format": "instruction",
  "hyperparams": {
    "lora": "true",
    "lora_r": 32,
    "n_evals": 5,
    "n_epochs": 3,
    "batch_size": "max",
    "lora_alpha": 64,
    "lora_dropout": 0.05,
    "min_lr_ratio": 0.1,
    "warmup_ratio": 0.1,
    "weight_decay": 0,
    "learning_rate": 0.00005,
    "max_grad_norm": 1,
    "base_model_size": "4B",
    "train_on_inputs": "false",
    "training_method": "sft",
    "lr_scheduler_type": "cosine",
    "scheduler_num_cycles": 0.5,
    "lora_trainable_modules": "k_proj,up_proj,o_proj,q_proj,down_proj,v_proj,gate_proj"
  }
}
```

## Training Data

The model was trained on 19,297 rows of adapted data with the following domain distribution: corporate-business (52%), technology (12%), writing-editing-communication (10%), how-to (7%), code (5%), math (2%), legal (2%), science (2%), career-workplace (2%), academic-education (2%), data-analysis-visualization (2%).

## Model Evaluation

The model was evaluated on an in-distribution held-out test set as well as a broader domain-specific test set to measure generalization.


![Win rates](win-rates.png)

| Domain | Win rate vs. base model |
| --- | --- |
| corporate-business | 72% |

## How to use

```bash
pip install torch transformers peft accelerate
```

```python
from transformers import AutoModelForCausalLM, AutoTokenizer, pipeline
from peft import PeftModel

BASE = "google/gemma-3-4b-pt"
ADAPTER = "atharva2620/adaption_northstar_support_sft"

base = AutoModelForCausalLM.from_pretrained(BASE, dtype="auto", device_map="auto")
# Merge the LoRA weights into the base for faster inference
model = PeftModel.from_pretrained(base, ADAPTER).merge_and_unload()
model.eval()
tokenizer = AutoTokenizer.from_pretrained(BASE)

pipe = pipeline("text-generation", model=model, tokenizer=tokenizer)

# Trained on raw text in this frame (the base has no chat template)
prompt = "### Instruction:\nHello!\n\n### Response:\n"
out = pipe(prompt, max_new_tokens=512, do_sample=True, temperature=0.6, return_full_text=False)
print(out[0]["generated_text"].split("### Instruction:")[0].strip())
```
