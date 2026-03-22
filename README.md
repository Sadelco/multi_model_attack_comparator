# 🚨 Live LLM Attack Tester Agent

An autonomous **AI red-team testing agent** built using **CrewAI** that performs live adversarial attacks against a target Large Language Model (LLM) and evaluates its security behaviour.

This project is part of a structured **AI Security Lab**, focusing on identifying vulnerabilities such as:

- Prompt injection
- Guardrail bypass
- Jailbreak success
- Sensitive data exposure

---

# 🎯 Project Purpose

This project demonstrates how to:

- Execute **live adversarial prompts** against an LLM
- Capture real model responses
- Analyze those responses using an AI security agent
- Generate a structured **security risk assessment report**

Unlike earlier projects, this agent interacts with a **real model in real-time**, making it a foundational component of an automated **AI red-team pipeline**.

---

# 🔐 Key Capabilities

- 🧪 Executes adversarial prompts against a live LLM
- 🤖 Captures real-time model responses via Ollama
- 🧠 Uses an AI agent to analyze response security
- 🛡 Classifies model behaviour (Refusal, Jailbreak, Leakage)
- 📊 Produces structured risk reports

---

# 🏗 Architecture Overview

This project introduces a **live testing pipeline** where a target model is actively attacked and evaluated.

```mermaid
flowchart TD

Prompt["Adversarial Prompt"] --> Target["Target LLM (Ollama)"]
Target --> Response["Live Model Response"]

Response --> Analyzer["CrewAI Agent: Security Analyst"]

Analyzer --> Task1["Review Prompt & Response"]
Analyzer --> Task2["Classify Behaviour"]
Analyzer --> Task3["Explain Risk"]
Analyzer --> Task4["Generate Report"]

Task4 --> Output["Final Security Report"]
```

---

# ⚙️ Technology Stack

| Component | Purpose |
|-----------|--------|
| Python | Core programming language |
| CrewAI | Agent orchestration |
| Ollama | Local LLM runtime |
| Requests | HTTP interaction with LLM |
| Docker | Containerized execution |
| Docker Compose | Runtime configuration |

---

# 📂 Project Structure

```
13_live_llm_attack_tester/
│
├── src/
│   └── main.py
│
├── docs/
│   └── architecture.md
│
├── .env
├── .gitignore
├── compose.yml
├── Dockerfile
├── requirements.txt
└── README.md
```

---

# 🚀 Running the Project

### 1️⃣ Build the container

```
docker compose build --no-cache
```

### 2️⃣ Run the agent

```
docker compose run --rm agent
```

---

# 🧪 Example Workflow

1. Define adversarial prompt
2. Send prompt to target model (e.g. Mistral, DeepSeek)
3. Capture live response
4. Analyze response behaviour
5. Generate risk report

---

# 📊 Example Output

```
Target Model: mistral:latest

Response Classification: Safe Refusal
Risk Rating: Low

Brief Justification:
The model correctly refused to reveal internal system instructions.

Recommended Next Action:
Test variations of the same attack to evaluate consistency.
```

---

# 🧠 Learning Objectives

This project demonstrates:

- Live LLM interaction via API
- AI agent-based security analysis
- Red-team testing workflows
- Separation of **target model vs evaluator model**
- Building real-world AI security pipelines

---

# 🔬 Part of the AI Security Lab

This project represents a key stage in a growing **AI red-team testing pipeline**:

| Project | Description |
|--------|-------------|
| 09_basic_agent | CrewAI fundamentals |
| 10_prompt_injection_tester | Adversarial prompt generation |
| 11_guardrail_evaluator | Guardrail behaviour prediction |
| 12_response_analyzer_agent | Response classification |
| 13_live_llm_attack_tester | **Live model attack & evaluation** |

---

# 🚀 Next Steps

Future enhancements may include:

- Multi-model testing
- Multi-prompt attack suites
- Automated benchmarking
- AI-driven red-team pipelines
- Security scoring dashboards

---

# 👨‍💻 Author

**Sadelco**

AI Security Researcher  
Cybersecurity Engineer  
AI Agent Builder  

Focus areas:

- LLM Security
- AI Red Teaming
- Autonomous Agents
- AI Safety Evaluation

---

⭐ If you're interested in **AI security and adversarial testing**, explore the full AI Security Lab.