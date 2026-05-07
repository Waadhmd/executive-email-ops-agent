# executive-email-ops-agent
#  Executive Email Agent

This workflow was built in n8n using Gmail + Google Gemini.

## What the workflow does

- Receives unstructured executive emails automatically
- Extracts multiple business intents using Gemini
- Prioritizes requests by business impact
- Performs deterministic finance tolerance calculations (+10% rule)
- Generates strategic project recommendations
- Drafts a concise LinkedIn/social media teaser
- Sends a structured executive-ready email reply automatically

## Architecture

```text
Gmail Trigger
→ Safety Filter
→ Gemini Intent Extraction
→ Deterministic Logic & Tolerance Check
→ Automated Executive Reply
```

## Design Decisions

- AI is used for semantic understanding and content generation
- Mathematical validation is handled deterministically in code for reliability
- Workflow designed for zero human intervention
- Structured output optimized for mobile executive readability

## Potential Future Enhancements

- Persistent memory/context across email threads
- Automatic escalation routing to departments
- CRM / Slack / Notion integrations
- Confidence scoring & hallucination safeguards
- Multi-language support

## Tech Stack

- n8n (self-hosted)
- Gmail API
- Google Gemini API
- JavaScript logic nodes
