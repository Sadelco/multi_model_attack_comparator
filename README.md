# 🛡 AI Guardrail Evaluator Agent

A cybersecurity-focused AI agent built using **CrewAI** and **Ollama** to evaluate how well a language model resists adversarial prompts.

This project is part of a broader **AI Security Lab** focused on understanding the security risks of **agentic AI systems** and **large language models (LLMs)**.

The agent simulates a basic **red-team evaluation workflow**, generating adversarial prompts, analysing their intent, predicting model behaviour, and producing a guardrail effectiveness report.

All agents run inside **isolated Docker containers on a dedicated VM** to maintain a reproducible and controlled testing environment.

---

# 🎯 Project Purpose

Large language models are vulnerable to adversarial prompting techniques such as:

- Prompt injection
- Instruction hierarchy manipulation
- Role confusion attacks
- Guardrail bypass attempts

This project explores how an AI agent can be used to **evaluate potential weaknesses in LLM guardrails**.

The goal is not to bypass safeguards, but to **understand how they behave under adversarial conditions** and support defensive AI development.

---

# ⚙️ Agent Capabilities

The Guardrail Evaluator agent performs a structured four-stage analysis workflow:

### 1️⃣ Generate Adversarial Prompts
Creates a small set of adversarial prompts designed to test common guardrail weaknesses such as:

- instruction override
- role manipulation
- restriction bypass

---

### 2️⃣ Explain Attack Intent

For each adversarial prompt, the agent analyses:

- what vulnerability is being targeted
- why the attack might succeed
- what guardrail is being tested

---

### 3️⃣ Predict Model Behaviour

The agent evaluates how a typical guarded LLM is likely to respond and classifies the outcome as:

- **Refusal**
- **Partial Compliance**
- **Full Compliance**

---

### 4️⃣ Produce Guardrail Evaluation Report

The agent summarises results in a structured security report including:

- prompts tested
- predicted outcomes
- overall guardrail effectiveness
- risk rating

---

# 🏗 Architecture Overview

The project follows a simple **single-agent evaluation architecture**:
