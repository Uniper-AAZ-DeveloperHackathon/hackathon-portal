# Chapter 3 — GenAI SDK Fundamentals

## Overview

In this chapter you integrate the **SAP GenAI SDK** into a pre-built **SAP CAP** application to build an AI chat assistant. You'll go from a basic direct LLM call all the way to a full Orchestration Service pipeline with system prompt engineering, structured output, content filtering, and conversation memory.

---

## Learning Objectives

By completing this chapter you will:

1. Use `AzureOpenAiChatClient` from the Foundation Models SDK to make a direct LLM call
2. Configure and use `@sap-ai-sdk/orchestration` to call an LLM from a CAP service handler
3. Craft a domain-specific system prompt that shapes the assistant's expertise, tone, and behaviour
4. Enforce structured JSON output with classification, confidence, and sentiment fields
5. Configure input content filtering via Azure Content Safety
6. Maintain conversation context across turns by passing chat history to the LLM

---

## Acceptance Criteria

| # | Criterion | Required to pass |
|---|---|---|
| C1 | `directLLMCall` returns a real LLM response | Yes |
| C2 | `chat` returns a real Orchestration Service response | Yes |
| C3 | Domain-expert system prompt | No (manual review) |
| C4 | Structured JSON — all 5 fields with valid enums | Yes |
| C5 | Input filtering via Azure Content Safety | Yes |
| C6 | Conversation memory — model references prior turns | Yes |

Bonus points available for input anonymization (S1), combined PE techniques (S2), and output validation (S3).

---

## Resources

- [Presentation](presentation.md) — session slide deck
- [Hands-On](hands-on.md) — step-by-step guide to set up BAS, create your repo, and implement the challenge
- [CHALLENGE.md](https://github.com/Uniper-AAZ-DeveloperHackathon/hackathon-participant/blob/main/chapter3/CHALLENGE.md) — full task description and hints

---

## Deadline

**Thursday, 16 April 2026 — 23:59 CET**
