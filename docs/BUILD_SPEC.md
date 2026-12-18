# Northstar support model — what I'm building

I want a small model that answers SaaS support tickets for a fake product called Northstar (project management), without breaking basic support policies.

## Why this
Support replies are easy to judge. I can show a clear before/after on the same tickets.

## How I'll score it
- Same eval tickets for baseline and adapted model
- Score replies 0–5 on correctness + tone + policy
- Also track how often it breaks policy (passwords, fake refunds, etc.)

## AutoScientist goal (plain English)
Make support replies better than the base model on my eval set, keep policy mistakes under 2%, stay short and useful, never invent refunds or ask for passwords.
