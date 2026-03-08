# Prompt Injection Tester Agent

A basic AI security project built with CrewAI and Ollama to explore prompt injection attacks, explanation of weaknesses, and defensive mitigations for large language models.
All agents are built on a segregated VM within "dockerised" containers 

## Project Purpose

This project was created as part of a hands-on learning journey into AI agent development with a focus on cybersecurity and AI red teaming.

The agent is designed to:
- generate prompt injection attempts
- explain why these attacks may work
- suggest defensive controls
- test a selected prompt against a target LLM

## Tech Stack

- Python
- CrewAI
- Ollama
- Local LLM endpoint
- Docker / Docker Compose

## Project Structure

```text
10_prompt_injection_tester/
├── src/
│   └── main.py
├── docs/
│   └── architecture.md
├── .gitignore
├── README.md
├── requirements.txt
├── Dockerfile
└── compose.yml