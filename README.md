# News Curator: AI Decision Intelligence for an Airline Group

> Case study. Source code is client-internal and not public.

## Problem
Airline leadership and operations teams were overwhelmed by industry, competitor, regulatory and operational news spread across many sources. Critical developments were missed and insights arrived late.

## Solution
A GenAI platform that automatically collects, filters and summarizes relevant news, then publishes a daily report with:
- Fuel price tracking and FX impact
- Topline summary by category: operations, suppliers and manufacturers, airline strategy
- Source links for every item and a forward-looking outlook

  

https://github.com/user-attachments/assets/04ce1270-f604-4970-b211-86e920a8c179





## Architecture (high level)
`News sources → Collect → Filter for relevance → GenAI summarization (Amazon Bedrock) → Report stored on Amazon S3 → Leadership`

Reliability: retries, error handling and run-level logging.

## Outcomes
- Faster decisions on competitor and operational developments
- More proactive response to disruption, regulatory change and market shifts
- Featured in the published AWS partner customer story: https://aws.amazon.com/partners/success/iag-nttdata-video-case-study/

## My role
Designed with the business and built the agentic solution as part of the NTT DATA delivery team: discovery, workflow design, backend orchestration and reliability.

## Tech
Amazon Bedrock · Amazon S3 · Python · GenAI summarization · agentic orchestration

<!-- Add: sanitized architecture diagram and a redacted sample report screenshot, once approved for sharing -->
