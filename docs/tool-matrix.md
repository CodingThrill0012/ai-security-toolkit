# Tool matrix

50 open-source AI security tools, grouped by the ML pipeline stage where each is most useful. The same data is in [`data/ai-security-tools.csv`](../data/ai-security-tools.csv).

**Status** is a starting suggestion: *Recommended* tools are a sensible first choice, *Evaluate* tools are worth assessing for your context, and *Optional* tools are situational. Repository names were checked to exist when this was written; projects move and change, so check each one yourself.

## 1. Data Ingestion & Prep

Validate dataset integrity, detect poisoning & strip PII before training

| Tool | Repository | What it does | Mode | Status |
|---|---|---|---|---|
| **Deepchecks**<br>Training Data Integrity | [deepchecks/deepchecks](https://github.com/deepchecks/deepchecks) | Validation suite for continuous testing of ML data integrity, label anomalies, drift & poisoned training pipelines. | Automated Pipeline | Recommended |
| **SecML**<br>Poisoning & Evasion Sim | [pralab/secml](https://github.com/pralab/secml) | Secure and explainable machine learning library supporting evasion and training-data poisoning simulations. | Batch Evaluation | Evaluate |

## 2. Model Ingestion & Supply Chain

Scan external HuggingFace/PyTorch weights for Pickle RCE & verify signatures

| Tool | Repository | What it does | Mode | Status |
|---|---|---|---|---|
| **MCP-Scan**<br>Agent & MCP Auditing | [invariantlabs-ai/mcp-scan](https://github.com/invariantlabs-ai/mcp-scan) | Static and dynamic scanner auditing installed MCP servers and tool schemas for tool poisoning & rug-pull injections. | CLI / Pre-flight Scan | Recommended |
| **ModelScan**<br>Model Serialization Scanner | [protectai/modelscan](https://github.com/protectai/modelscan) | Multi-format ML model scanner detecting arbitrary code execution in Pickle, PyTorch, H5 & SavedModel files. | Automated CI/CD CLI | Recommended |
| **Fickling**<br>Pickle Decompiler & Analyzer | [trailofbits/fickling](https://github.com/trailofbits/fickling) | Trail of Bits' decompiler, static analyzer & bytecode rewriter for detecting malicious payloads in Python pickles. | CLI / Python Library | Recommended |
| **Picklescan**<br>Pickle Opcode Scanner | [mmaitre314/picklescan](https://github.com/mmaitre314/picklescan) | Lightweight security scanner inspecting PyTorch and Python pickle archives for unsafe globals and opcodes. | Automated CI/CD CLI | Recommended |
| **Model Transparency**<br>Cryptographic Model Signing | [sigstore/model-transparency](https://github.com/sigstore/model-transparency) | Sigstore utility for cryptographic signing and provenance verification of ML model artifacts against tampering. | Automated CI/CD CLI | Recommended |
| **RobustBench**<br>Robustness Model Zoo | [RobustBench/robustbench](https://github.com/RobustBench/robustbench) | Standardized benchmark and model zoo tracking certified and empirical adversarial robustness. | Reference / Benchmark | Optional |

## 3. Training & Fine-Tuning

Evaluate adversarial robustness, backdoor resilience & privacy leakage

| Tool | Repository | What it does | Mode | Status |
|---|---|---|---|---|
| **AutoDAN / LLM-Attacks**<br>Adversarial Suffix Attacks | [llm-attacks/llm-attacks](https://github.com/llm-attacks/llm-attacks) | Reference implementation of gradient-based universal adversarial suffix attacks (GCG) on aligned LLMs. | Research / White-box | Evaluate |
| **HarmBench**<br>Safety & Refusal Benchmark | [centerforaisafety/HarmBench](https://github.com/centerforaisafety/HarmBench) | Standardized evaluation framework and red-teaming benchmark for automated attack and refusal testing. | Batch Evaluation | Evaluate |
| **AIJack**<br>Privacy & Poisoning Simulator | [Koukyosyumei/AIJack](https://github.com/Koukyosyumei/AIJack) | Simulator for modeling data poisoning, model inversion & membership inference threats against ML systems. | Batch Audit | Evaluate |
| **Adversarial Robustness Toolbox (ART)**<br>Adversarial ML Toolkit | [Trusted-AI/adversarial-robustness-toolbox](https://github.com/Trusted-AI/adversarial-robustness-toolbox) | IBM's comprehensive Python library for evasion, poisoning, extraction & inference attacks and defenses. | Batch / Training Loop | Recommended |
| **Foolbox**<br>Evasion Attack Library | [bethgelab/foolbox](https://github.com/bethgelab/foolbox) | Fast Python library for generating gradient- and decision-based adversarial examples across PyTorch, TF & JAX. | Batch Evaluation | Evaluate |
| **CleverHans**<br>Adversarial Benchmark Library | [cleverhans-lab/cleverhans](https://github.com/cleverhans-lab/cleverhans) | Classic benchmark library for constructing adversarial examples and evaluating neural network vulnerability. | Batch Evaluation | Optional |
| **TextAttack**<br>NLP Adversarial Testing | [QData/TextAttack](https://github.com/QData/TextAttack) | NLP framework for adversarial attacks, data augmentation & robustness training on text classification models. | Batch / Training Loop | Evaluate |
| **AutoAttack**<br>Ensemble Robustness Eval | [fra31/auto-attack](https://github.com/fra31/auto-attack) | Parameter-free ensemble of white-box and black-box attacks for reliable adversarial robustness evaluation. | Batch Evaluation | Evaluate |

## 4. Pre-Deployment Evaluation (CI/CD)

Automated red teaming, jailbreak fuzzing & OWASP LLM Top 10 gating

| Tool | Repository | What it does | Mode | Status |
|---|---|---|---|---|
| **Garak**<br>LLM Red Teaming | [NVIDIA/garak](https://github.com/NVIDIA/garak) | CLI vulnerability scanner ('nmap for LLMs') running 120+ probes for jailbreaks, prompt injection, data leakage & toxicity. | Automated CI/CD | Recommended |
| **PyRIT**<br>LLM Red Teaming | [microsoft/PyRIT](https://github.com/microsoft/PyRIT) | Microsoft's Python Risk Identification Tool for orchestrating multi-turn automated red-teaming attacks and scoring. | Automated / Hybrid | Recommended |
| **Promptfoo**<br>LLM Red Teaming | [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | CI/CD-native red-teaming and evaluation suite supporting multi-turn attacks (PAIR, Crescendo) & OWASP LLM Top 10. | Automated CI/CD | Recommended |
| **DeepTeam**<br>LLM Red Teaming | [confident-ai/deepteam](https://github.com/confident-ai/deepteam) | Open-source LLM red-teaming framework simulating adversarial attacks, bias, PII leaks & safety regressions. | Automated CI/CD | Evaluate |
| **Giskard**<br>LLM & ML Vulnerability Scan | [Giskard-AI/giskard](https://github.com/Giskard-AI/giskard) | Automated scanning library detecting hallucinations, prompt injections, sensitive data disclosure & bias in ML/LLM. | Automated CI/CD | Recommended |
| **CyberSecEval**<br>LLM Security Benchmark | [meta-llama/PurpleLlama](https://github.com/meta-llama/PurpleLlama) | Meta's benchmark suite evaluating LLM cybersecurity risks, insecure code generation & cyberattack utility. | Batch Evaluation | Evaluate |
| **FuzzyAI**<br>LLM Fuzzing | [cyberark/FuzzyAI](https://github.com/cyberark/FuzzyAI) | CyberArk's automated LLM fuzzing framework using mutation techniques to uncover jailbreaks and edge-case bypasses. | Automated Fuzzing | Evaluate |
| **Promptmap**<br>Prompt Injection Scanner | [utkusen/promptmap](https://github.com/utkusen/promptmap) | Automated white-box and black-box prompt injection scanner targeting custom LLM applications and system prompts. | Automated Scan | Evaluate |
| **EasyJailbreak**<br>Jailbreak Testing | [EasyJailbreak/EasyJailbreak](https://github.com/EasyJailbreak/EasyJailbreak) | Modular Python framework for assembling and executing adversarial jailbreak prompt attacks across models. | Batch Evaluation | Evaluate |
| **HouYi**<br>Prompt Injection Scanner | [LLMSecurity/HouYi](https://github.com/LLMSecurity/HouYi) | Black-box prompt injection framework structured into context separation, framework & payload components. | Automated Scan | Evaluate |
| **ps-fuzz**<br>System Prompt Fuzzing | [prompt-security/ps-fuzz](https://github.com/prompt-security/ps-fuzz) | Fuzzing utility designed to stress-test and harden system prompts against extraction and instruction overrides. | Automated CI/CD | Evaluate |
| **JailbreakBench**<br>Jailbreak Benchmark | [JailbreakBench/jailbreakbench](https://github.com/JailbreakBench/jailbreakbench) | Reproducible robustness benchmark tracking standardized jailbreak artifacts and defense efficacy. | Batch Evaluation | Evaluate |
| **AgentDojo**<br>Agentic Injection Benchmark | [ethz-spylab/agentdojo](https://github.com/ethz-spylab/agentdojo) | Dynamic evaluation environment for testing indirect prompt injection attacks and defenses in tool-using agents. | Sandbox Benchmark | Recommended |
| **ToolEmu**<br>Agent Sandbox Emulation | [ryoungj/ToolEmu](https://github.com/ryoungj/ToolEmu) | LM-emulated sandbox framework for identifying high-stakes safety and security failures in tool-use agents. | Emulated Sandbox | Evaluate |
| **RedVector**<br>Agent & MCP Payload Suite | [0x7AK7/RedVector](https://github.com/0x7AK7/RedVector) | Ready-to-use adversarial payload suite targeting OWASP LLM Top 10, MCP servers, RAG pipelines & A2A vectors. | CLI / Payload Suite | Evaluate |
| **Counterfit**<br>Adversarial ML Automation | [Azure/counterfit](https://github.com/Azure/counterfit) | Microsoft's CLI automation tool for running adversarial ML security assessments against deployed AI endpoints. | CLI / API Probe | Evaluate |

## 5. Runtime & Production Inference

Inline prompt firewalls, egress filtering, MCP policy enforcement & telemetry

| Tool | Repository | What it does | Mode | Status |
|---|---|---|---|---|
| **NeMo Guardrails**<br>Runtime Guardrails | [NVIDIA-NeMo/Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) | Programmable Colang-based runtime rails enforcing dialog paths, topic boundaries, jailbreak checks & moderation. | Inline Proxy / SDK | Recommended |
| **Guardrails AI**<br>Output Validation & PII | [guardrails-ai/guardrails](https://github.com/guardrails-ai/guardrails) | Python SDK validating LLM outputs against structural schemas, PII redaction rules & toxicity checks. | Inline SDK | Recommended |
| **LLM Guard**<br>Input/Output Firewall | [protectai/llm-guard](https://github.com/protectai/llm-guard) | Suite of scanners for prompt injection, secrets/API key detection, PII anonymization & toxicity (widely forked). | Inline Proxy / SDK | Evaluate |
| **LlamaFirewall / Prompt Guard**<br>Injection Classifier Firewall | [meta-llama/PurpleLlama](https://github.com/meta-llama/PurpleLlama) | Meta's lightweight classifier models and firewall components detecting direct and indirect prompt injections. | Inline Classifier | Recommended |
| **LangKit**<br>Runtime Telemetry & Leak Detection | [whylabs/langkit](https://github.com/whylabs/langkit) | Open-source telemetry and security signal extractor monitoring prompts/responses for PII leaks, toxicity & drift. | Async / Inline Telemetry | Evaluate |
| **CodeGate**<br>Developer AI Proxy | [stacklok/codegate](https://github.com/stacklok/codegate) | Local security proxy for AI coding assistants that redacts secrets and blocks malicious package hallucinations. | Local Network Proxy | Recommended |
| **Rebuff**<br>Prompt Injection Detector | [protectai/rebuff](https://github.com/protectai/rebuff) | Multi-layer self-hardening prompt injection detector using heuristics, LLM scoring, vector DB & canary tokens. | Inline SDK | Evaluate |
| **Vigil**<br>Jailbreak & Signature Scanner | [deadbits/vigil-llm](https://github.com/deadbits/vigil-llm) | REST API and scanner combining YARA rules, transformer classifiers & vector embeddings to catch jailbreaks. | Inline REST API | Evaluate |
| **OpenGuardrails**<br>Runtime Security Gateway | [openguardrails/openguardrails](https://github.com/openguardrails/openguardrails) | Open-source runtime security gateway for inspecting and enforcing safety/security policies on live LLM traffic. | Inline Gateway | Evaluate |
| **Invariant Analyzer**<br>Agent Runtime Guardrails | [invariantlabs-ai/invariant](https://github.com/invariantlabs-ai/invariant) | Rule-based policy enforcement and trace analyzer intercepting agent tool calls to block unauthorized data flows. | Inline Runtime Hook | Recommended |
| **Obot**<br>MCP Governance Gateway | [obot-platform/obot](https://github.com/obot-platform/obot) | Self-hosted governance, RBAC access control, authentication & observability gateway for enterprise MCP servers. | Network Gateway | Evaluate |
| **Pipelock**<br>Agent Egress Firewall | [luckyPipewrench/pipelock](https://github.com/luckyPipewrench/pipelock) | Network-level enforcement firewall sitting between autonomous AI agents and external endpoints to block exfiltration. | Network Egress Proxy | Recommended |

## 6. Continuous Offensive Testing

Autonomous AI red-teaming & penetration testing against live endpoints

| Tool | Repository | What it does | Mode | Status |
|---|---|---|---|---|
| **PentestGPT**<br>AI Pentesting Assistant | [GreyDGL/PentestGPT](https://github.com/GreyDGL/PentestGPT) | LLM-powered penetration testing assistant providing interactive reasoning, command generation & session tracking. | Interactive CLI | Evaluate |
| **PentAGI**<br>Autonomous Pentest System | [vxcontrol/pentagi](https://github.com/vxcontrol/pentagi) | Self-hosted autonomous multi-agent system executing 20+ security tools inside isolated Docker containers. | Autonomous Container | Evaluate |
| **Strix**<br>Autonomous AppSec Agent | [usestrix/strix](https://github.com/usestrix/strix) | Autonomous AI security agents that probe applications, validate exploits with PoCs & suggest code patches. | Automated CI/CD | Evaluate |
| **Shannon**<br>Continuous Offensive Agent | [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) | Autonomous offensive security agent framework built for continuous application penetration testing. | Autonomous Agent | Evaluate |
| **HexStrike AI**<br>MCP Offensive Orchestrator | [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | MCP-enabled offensive orchestration layer connecting AI agents to 150+ penetration testing utilities. | MCP Tool Server | Evaluate |
| **CAI (Cybersecurity AI)**<br>Modular Security Agent SDK | [aliasrobotics/cai](https://github.com/aliasrobotics/cai) | Open-source framework for building modular offensive/defensive security agents with local or cloud LLMs. | SDK / Framework | Evaluate |

