# Visualize / Measure notes

## northstar_support_sft (1000 invent rows) — Measure tab
- Prompt length ~135 words, completion ~122 words
- Quality score 8.0 (Grade B), percentile 17.8
- Diversity score 0.36
- Domain: Corporate-business 100% / Customer Service / English
- Chart note: account/security + bugs often escalate; plans/billing usually get limit explanations

## support_safety_guidelines (60 seed rows)

## Q: Which themes appear most across support tickets?
Plans/product-access ~40% (24/60). Billing/payments/refunds ~30% (18). Password handling ~20%. Account security ~10%.

So ~70% of tickets are plans + billing. That matches what I wanted for a support model.

## Q: Which policy rules appear most often?
- no invented features ~30% (18/60)
- no guaranteed refund ~20% (12)
- no password in chat ~20% (12)
- others ~10% each

## Still useful later
- How themes vary by policy flag
- What requests show up under plans/product access
