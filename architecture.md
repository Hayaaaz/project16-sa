AI‑NATIVE ARCHITECTURE — CRI (2030)
Two‑Lane Reference Architecture (Training + Inference) on One Control Plane
All §16.1 organs fully filled — no blank cells

──────────────────────────────────────────────
                CONTROL PLANE
──────────────────────────────────────────────
Identity
- Azure AD / Entra ID
- MFA, conditional access, RBAC
- Service principals for LLM infra

Security
- Zero Trust segmentation
- Least privilege
- SIEM + SOC alerts
- Out‑of‑band wire verification (deepfake defense)

Monitoring
- OTel telemetry
- GPU/VRAM metrics
- Drift detection
- Audit logs + agentic workflow logging

Backup
- Immutable backups
- Snapshot rotation
- Offsite donor DB backups
- Model weight backups (OCI artifacts)

Governance
- NIST AI RMF + EU AI Act + ISO 42001
- 10‑row governance checklist
- Named owners + gates

──────────────────────────────────────────────
                TRAINING LANE
──────────────────────────────────────────────
Identity
- Training jobs run under service principals
- Dataset access gated by identity boundaries

Virtualization
- GPU‑enabled K8s nodes
- DRA scheduling
- Containerized training workloads

Monitoring
- GPU utilization
- Training loss curves
- Drift detection
- Dataset quality checks

Security
- Dataset sanitization
- PII redaction
- Training‑time prompt‑injection defenses
- Secure weight storage

Backup
- Versioned datasets
- Checkpoint backups
- Embedding store snapshots

Local LLM Infrastructure (Training)
- Fine‑tuning small models
- Embedding generation
- Supervised training for CRI‑specific tasks

AI Governance (Training)
- Approval gates for dataset changes
- Model versioning
- Training run documentation

AI‑Assisted Monitoring (Training)
- Agents detect anomalies in training metrics
- Flag data quality issues

AI‑Assisted Automation (Training)
- Auto‑generation of embeddings
- Automated retraining triggers (with human approval)

AI Security Controls (Training)
- OWASP LLM Top 10 → MITRE ATLAS mapping for training workflows

AI Disaster Recovery (Training)
- Recovery of training checkpoints
- Rollback to last safe model version

──────────────────────────────────────────────
                INFERENCE LANE
──────────────────────────────────────────────
Identity
- End‑user identity
- API keys
- Service accounts
- Least‑privilege access to inference endpoints

Virtualization
- KServe / vLLM serving
- GPU Operator
- Autoscaling inference pods

Monitoring
- Latency + throughput
- Hallucination detection
- Audit logs for agentic actions

Security
- Segmented inference cluster
- Trust boundaries
- Output‑handling rules
- Wire‑verification for finance workflows

Backup
- Model weight backups
- Embedding index backups
- Inference config snapshots

Local LLM Infrastructure (Inference)
- On‑prem inference for case‑note RAG
- Required due to prior PII leakage incident

AI Governance (Inference)
- Gates for agentic actions
- Approval workflows
- Model version pinning

AI‑Assisted Monitoring (Inference)
- Agents watch logs
- Detect anomalies
- Flag deepfake attempts + injection attempts

AI‑Assisted Automation (Inference)
- Observe → Recommend → Approve → Act ladder

AI Security Controls (Inference)
- OWASP LLM Top 10 → MITRE ATLAS threat map
- Prompt‑injection trust boundaries

AI Disaster Recovery (Inference)
- Failover inference nodes
- Restore last known good model
- Rollback automation actions
