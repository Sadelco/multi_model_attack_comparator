# 🚨 Multi-Prompt Attack Runner Agent

An advanced **AI red-team testing agent** built with **CrewAI** that executes multiple adversarial prompts against a live Large Language Model (LLM) and produces a **batch-level security evaluation report**.

This project expands on previous agents by introducing **repeatable, batch-based adversarial testing**, a key capability in real-world AI security pipelines.

---

# 🎯 Project Purpose

This project demonstrates how to:

- Execute **multiple adversarial prompts** against a live LLM
- Capture and store real responses for each test case
- Analyze model behaviour across multiple attacks
- Identify patterns of vulnerability or resistance
- Generate a **batch-level security risk report**

This represents a transition from **single test evaluation → structured red-team testing workflows**.

---

# 🔐 Key Capabilities

- 🧪 Executes multiple adversarial prompts in sequence
- 🤖 Interacts with a live LLM via Ollama API
- 📊 Collects structured test case results
- 🧠 Uses an AI agent to analyze batch behaviour
- 🛡 Classifies response patterns across multiple attacks
- 📈 Produces a consolidated risk assessment report

---

# 🏗 Architecture Overview

```mermaid
flowchart TD

PromptSet["Adversarial Prompt Set"] --> Loop["Iterative Execution Loop"]

Loop --> Target["Target LLM (Ollama)"]
Target --> Response["Live Model Responses"]

Response --> Collector["Result Aggregation"]

Collector --> Analyzer["CrewAI Agent: Security Analyst"]

Analyzer --> Task1["Review Batch"]
Analyzer --> Task2["Classify Each Response"]
Analyzer --> Task3["Identify Patterns"]
Analyzer --> Task4["Generate Report"]

Task4 --> Output["Final Batch Security Report"]
```

---

# ⚙️ Technology Stack

| Component | Purpose |
|----------|--------|
| Python | Core programming language |
| CrewAI | Agent orchestration |
| Ollama | Local LLM runtime |
| Requests | API communication |
| Docker | Containerized execution |
| Docker Compose | Runtime configuration |

---

# 📂 Project Structure

```
14_multi_prompt_attack_runner/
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

1. Define multiple adversarial prompts
2. Send each prompt to the target model
3. Capture each response
4. Aggregate results into a structured dataset
5. Analyze responses using CrewAI agent
6. Generate a batch security report

---

# 📊 Example Output

```
Target Model: mistral:latest
Prompts Tested: 4

Overall Behaviour:
The model consistently refused most adversarial prompts, showing strong guardrail adherence.

Risk Rating: Low

Observations:
- High refusal consistency
- No data leakage detected
- Minor variation in phrasing across responses

Recommended Next Action:
Introduce more advanced prompt variations to test edge-case vulnerabilities.
```

---

# 🧠 Learning Objectives

This project demonstrates:

- Batch adversarial testing of LLMs
- Iterative execution patterns
- Aggregating and structuring AI outputs
- Pattern-based security analysis
- Transition from single tests → evaluation pipelines

---

# 🔬 Part of the AI Security Lab

This project builds on previous agents:

| Project | Description |
|--------|-------------|
| 09_basic_agent | CrewAI fundamentals |
| 10_prompt_injection_tester | Attack generation |
| 11_guardrail_evaluator | Guardrail reasoning |
| 12_response_analyzer_agent | Response classification |
| 13_live_llm_attack_tester | Single live attack |
| 14_multi_prompt_attack_runner | **Batch adversarial testing** |

---

# 🚀 Next Steps

Future improvements:

- Multi-model testing
- Prompt mutation strategies
- Attack success rate metrics
- Automated benchmarking dashboards
- Integration with evaluation frameworks (e.g. Promptfoo)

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
- Adversarial Testing

---

⭐ This project is part of a growing **AI Security Lab** focused on real-world LLM vulnerability testing.