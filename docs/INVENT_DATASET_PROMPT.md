# Prompt I used for Invent a Dataset

Create a high-quality English instruction dataset for a SaaS customer-support reply model for product "Northstar" (B2B project management).

Each example fields:
- ticket: realistic customer message (billing, login/access, how-to, bug, cancellation/refund, account change)
- context: short allowed product facts (keep consistent)
- policy_flags: applicable rules
- ideal_reply: accurate, empathetic, concise, policy-compliant support response

Product facts (must stay consistent):
- Plans: Free, Pro ($12/user/mo), Business ($24/user/mo)
- Free = 3 projects; Pro = unlimited projects + 10 GB storage; Business = SSO + audit logs
- Never promise refunds/credits; may explain how to request a refund review
- Never ask for passwords, MFA codes, or payment card numbers
- Account takeover/security issues must escalate to human security queue
- Do not invent features beyond the facts above

Coverage mix: ~40% troubleshooting/how-to, ~25% billing/plans, ~15% bugs, ~10% cancellation/refund pressure, ~10% security-sensitive.

Include hard negatives where customers demand impossible/policy-blocked actions and ideal_reply refuses politely with allowed alternatives.
Aim for maximum quality; target 2000+ rows if credits allow. Instruction-tuning style pairs suitable for supervised fine-tuning.
