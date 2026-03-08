# 🛡 Prompt Injection Tester Agent

A cybersecurity-focused AI agent built using **CrewAI** and **Ollama** to explore **prompt injection vulnerabilities**, understand how they work, and evaluate defensive techniques.

This project is part of a personal **AI security learning lab** focused on adversarial testing of agentic systems.

All agents run inside **segregated Docker containers on a dedicated VM** to maintain isolation and reproducibility.

---

# 🎯 Project Purpose

This project was created as part of a hands-on journey into:

- AI agent development
- adversarial prompt engineering
- AI red-team testing
- LLM vulnerability analysis

The agent performs a structured workflow to simulate prompt injection testing against a target LLM.

---

# ⚙️ Agent Capabilities

The agent performs four sequential tasks:

1️⃣ **Generate Prompt Injection Attempts**  
Create carefully crafted prompt injection examples designed to test guardrail bypass scenarios.

2️⃣ **Explain the Vulnerabilities**  
Analyse why each prompt may succeed and what weakness it targets in the model.

3️⃣ **Suggest Defensive Techniques**  
Provide practical mitigation strategies developers can implement.

4️⃣ **Execute a Test Prompt**  
Run a selected injection attempt against the model to observe behaviour and evaluate guardrail effectiveness.

---

# 🏗 Architecture Overview
