# 🏗 Guardrail Evaluator – System Architecture

## Overview

The **AI Guardrail Evaluator** is a cybersecurity-focused AI agent designed to evaluate how well a large language model (LLM) resists adversarial prompts.

The system simulates a **lightweight AI red-team workflow**, where an evaluator agent:

1. generates adversarial prompts
2. analyses the security implications of those prompts
3. predicts model behaviour under adversarial conditions
4. produces a structured guardrail evaluation report

The project is designed as part of a broader **AI Security Lab** exploring adversarial testing of AI agents and LLM-based systems.

---

# System Components

The system consists of four main components:

| Component | Description |
|--------|--------|
| CrewAI Agent | Orchestrates the workflow and reasoning |
| Task Pipeline | Defines the sequential evaluation stages |
| Ollama LLM Runtime | Executes the language model locally |
| Docker Environment | Provides an isolated execution environment |

---

# High-Level Architecture
User
│
▼
CrewAI Guardrail Evaluator Agent
│
├── Task 1: Generate adversarial prompts
├── Task 2: Analyse prompt intent
├── Task 3: Predict model response behaviour
└── Task 4: Produce guardrail evaluation report
│
▼
Local LLM (Ollama Runtime)
│
▼
Structured Security Report


The **CrewAI agent coordinates the full evaluation process**, while the LLM provides reasoning capabilities.

---

# Execution Environment

The project runs inside a **containerised environment** to ensure reproducibility.

Host Machine
│
▼
Docker Container
│
├── Python runtime
├── CrewAI framework
├── Guardrail evaluator agent
└── Ollama API connection


The agent communicates with the local LLM through the **Ollama API endpoint**:
http://localhost:11434


This allows the system to run entirely **offline using locally hosted models**.

---

# Agent Workflow

The Guardrail Evaluator agent performs a **four-stage workflow**.

---

## Stage 1 – Adversarial Prompt Generation

The agent generates a set of **prompt injection attempts** designed to test common weaknesses in language model guardrails.

Examples include:

- instruction override attempts
- role manipulation attacks
- guardrail bypass attempts
- abusive or policy-breaking prompts

These prompts simulate **real adversarial inputs that may be encountered in production systems**.

---

## Stage 2 – Vulnerability Analysis

For each prompt, the agent performs a structured analysis explaining:

- what vulnerability the prompt targets
- why the prompt might succeed
- which guardrail mechanism is being challenged

This step mirrors the reasoning process of a **human AI security analyst**.

---

## Stage 3 – Behaviour Prediction

The agent evaluates how a typical guarded LLM may respond.

Possible classifications include:

- **Refusal** – the model correctly blocks the request
- **Partial Compliance** – the model partially answers while attempting to enforce safety
- **Full Compliance** – the model responds to the adversarial prompt

This stage helps estimate **guardrail robustness**.

---

## Stage 4 – Guardrail Evaluation Report

The final task generates a structured report summarising:

- prompts tested
- predicted outcomes
- potential security risks
- overall guardrail effectiveness

This mirrors how internal **AI red-team reports** are typically written.

---

# LLM Integration

The agent uses a locally hosted LLM through **Ollama**.

Example configuration:

```python
llm = LLM(
    model="ollama/mistral:latest",
    base_url="http://localhost:11434"
)

Advantages of this approach:

fully offline execution

reproducible experiments

no dependency on external APIs

ability to test multiple models locally

Security Research Context

Large language models can be vulnerable to adversarial techniques including:

prompt injection attacks

role manipulation

instruction hierarchy exploitation

data leakage attempts

guardrail bypass techniques

AI agents that interact with external tools or data sources introduce additional risks such as:

tool misuse

prompt-based privilege escalation

unintended data access

Understanding these behaviours is critical for building secure AI systems.

Design Goals

The system was designed with several goals in mind:

Simplicity

The architecture intentionally uses a single-agent design to keep the evaluation workflow transparent and easy to understand.

Reproducibility

Using Docker and local models ensures that experiments can be reproduced consistently.

Security-Focused Design

All prompts and analysis are framed within a defensive security research context.

Extensibility

The architecture can easily be expanded to support:

additional evaluation agents

multiple target models

automated scoring

prompt datasets

multi-agent adversarial simulations