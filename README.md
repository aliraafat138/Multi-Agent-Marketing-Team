# AutoGen AI Agents – Multi-Agent Marketing Campaign Simulation

This project demonstrates a **Human-in-the-Loop (HIL) multi-agent AI system** using [AutoGen](https://github.com/microsoft/autogen) for brainstorming marketing campaigns. The system integrates multiple AI agents (Gemini, OpenAI) with a user proxy to collaboratively plan a campaign.

---

## Project Overview

The system simulates a **collaborative marketing team** where each AI agent plays a specific role:

- **CMO Agent (Gemini):** Defines strategic goals for the campaign.
- **Brand Marketer (OpenAI):** Suggests campaign hooks and messaging.
- **Social Media Strategist (OpenAI):** Provides a social media plan and content ideas.
- **User Proxy:** Represents a human user who can guide the discussion, intervene, or approve outputs.

The agents interact in a **group chat format**, allowing dynamic brainstorming with up to `max_turns` per session.

---

## Features

- Human-in-the-loop interaction with AI agents.
- Multi-model AI integration (Gemini, OpenAI).
- Structured prompts for marketing campaign ideation.
---
