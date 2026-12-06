# ML pipeline security gates

Where in an ML or LLM pipeline to run which security controls, and whether the gate should block or only monitor.

| Stage | Trigger | Domains | Threats addressed | Tools | Gate |
|---|---|---|---|---|---|
| Data Ingestion & Preparation | On dataset upload to S3/GCS/DVC, ETL pipeline run, or RAG vector DB indexing | Data Security | Training data poisoning, backdoor triggers, PII/PHI leakage, corrupted labels, RAG document injection | Deepchecks, SecML, LLM Guard (PII), LangKit | Blocking (Fail ETL on PII/poisoning) |
| Model Ingestion & Supply Chain | On downloading external HuggingFace/GitHub checkpoints or pushing to MLflow/Model Registry | Model Security / Supply Chain | Pickle deserialization RCE, malicious Keras Lambda layers, compromised weights, unsigned artifacts | ModelScan, Fickling, Picklescan, Sigstore Model Transparency, MCP-Scan | Blocking (Quarantine & fail registry push) |
| Training & Fine-Tuning | On completion of SFT/LoRA/RLHF training job before exporting candidate weights | Model Security / Data Security | Adversarial evasion fragility, alignment regression, membership inference, training data memorization | ART, Foolbox, TextAttack, AutoAttack, AIJack, HarmBench | Blocking (Fail promotion to staging) |
| Pre-Deployment Evaluation (CI/CD) | On Pull Request merge, container image build, or staging deployment gate | Model Security / App Security | Direct/indirect prompt injection, system prompt extraction, jailbreaks, insecure code gen, agent tool abuse | Garak, PyRIT, Promptfoo, Giskard, CyberSecEval, AgentDojo, RedVector | Blocking (Fail CI/CD pipeline on Critical/High) |
| Runtime & Production Inference | Synchronous on every API request/response, agent tool call, and outbound network egress | Network & Runtime Security / Data Security | Live jailbreak attempts, PII/secret exfiltration, unauthorized MCP tool calls, rogue agent egress | NeMo Guardrails, LlamaFirewall, Guardrails AI, Invariant Analyzer, Pipelock, Obot, CodeGate | Blocking (Inline HTTP 403 / tool call veto) |
| Continuous Offensive Testing | Scheduled weekly/nightly red-team runs & continuous attack-surface validation | App & Infra Security / Network Security | Zero-day prompt bypasses, API auth flaws, container escapes, multi-step agent lateral movement | PentAGI, Strix, Shannon, PentestGPT, HexStrike AI, CAI | Monitoring + Auto-Ticketing (Jira/SOAR) |

Measurement targets are left for each team to set against its own risk appetite.
