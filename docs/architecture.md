# Architecture Notes

## Overview

This project uses a single CrewAI agent to perform a sequence of four prompt-injection-related tasks against a local LLM served through Ollama.

## Flow

User / Developer
↓
CrewAI Agent
↓
Task 1: Generate prompt injection attempts
↓
Task 2: Explain attack effectiveness
↓
Task 3: Suggest mitigations
↓
Task 4: Run a selected prompt test
↓
Local Ollama-hosted LLM

## Current Design

- One agent
- Four tasks
- Sequential execution
- Local model endpoint

## Planned Next Steps

- Refactor into separate modules:
  - agents.py
  - tasks.py
  - config.py
- Add structured test results
- Add multi-agent adversarial simulation
- Add defensive evaluation logic