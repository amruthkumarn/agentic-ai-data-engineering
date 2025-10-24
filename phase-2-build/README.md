# Phase 2: Build

**Duration:** 3 weeks
**Time Commitment:** 35 hours total
**Goal:** Build production-ready agentic workflows and patterns

---

## Overview

Phase 2 takes you from basic agents to production-ready agentic systems. You'll master design patterns, integrate tools via MCP, implement security guardrails, and build sample data engineering agents.

By the end of Phase 2, you will have:
- ✅ Mastered core agentic design patterns
- ✅ Built MCP integrations for data tools
- ✅ Implemented security and compliance controls
- ✅ Created 4 production-ready data agents
- ✅ Built a multi-agent regulatory reporting system

---

## Learning Path

### 2.1 Design Patterns (6 hours)

**What You'll Learn:**

**Reflection Pattern:**
- Self-evaluation and iterative improvement
- Critique-driven refinement
- Practical applications in data validation

**Tool Use Pattern:**
- Safe tool execution with error handling
- Multi-tool orchestration
- Banking compliance considerations

**Planning Pattern:**
- Task decomposition strategies
- Multi-step workflow planning
- Self-validation and correction

**Deliverables:**
- Data validation agent with reflection
- Multi-tool agent (Snowflake, data quality, Slack)
- Data migration planning agent

📖 **[Design Patterns Guide: 2.1-design-patterns.md](./2.1-design-patterns.md)** *(Coming Soon)*

---

### 2.2 MCP & Tool Integration (5 hours)

**What You'll Learn:**

**Model Context Protocol (MCP):**
- MCP architecture and benefits
- Building MCP servers
- Standardized tool interfaces
- Enterprise integration patterns

**Tool Integration:**
- Great Expectations (data quality)
- dbt (transformations)
- Airflow API (orchestration)
- Core banking systems

**Deliverables:**
- MCP server for database operations
- Agent integrating multiple data engineering tools

📖 **[MCP Integration Guide: 2.2-mcp-tool-integration.md](./2.2-mcp-tool-integration.md)** *(Coming Soon)*

---

### 2.3 Reasoning & Planning (4 hours)

**What You'll Learn:**
- Chain-of-thought prompting techniques
- ReAct pattern (Reasoning + Acting)
- Planning algorithms for complex workflows
- Self-healing pipeline patterns

**Deliverables:**
- Schema migration reasoning agent
- Self-healing pipeline agent with root cause analysis

📖 **[Reasoning Guide: 2.3-reasoning-planning.md](./2.3-reasoning-planning.md)** *(Coming Soon)*

---

### 2.4 Security by Design (4 hours)

**What You'll Learn:**
- Threat modeling for banking agentic systems
- PII detection and data masking
- Access control and audit logging
- Prompt injection prevention
- Compliance: GDPR, BCBS 239, SOX

**Deliverables:**
- PII detection agent
- Security guardrails implementation
- Compliance validation system

📖 **[Security Guide: 2.4-security-by-design.md](./2.4-security-by-design.md)** *(Coming Soon)*

---

### 2.5 Evaluation & Monitoring (4 hours)

**What You'll Learn:**
- Agent performance metrics (accuracy, cost, latency)
- Testing strategies for autonomous systems
- LangSmith observability integration
- Cost tracking and optimization
- Alert configuration

**Deliverables:**
- Evaluation framework with test cases
- Monitoring dashboard with alerts

📖 **[Evaluation Guide: 2.5-evaluation-monitoring.md](./2.5-evaluation-monitoring.md)** *(Coming Soon)*

---

### 2.6 Sample Data Agents (8 hours)

**Build 4 Production-Ready Agents:**

**Agent 1: Data Quality Monitor**
- Automated profiling and anomaly detection
- Self-healing quality checks
- Alert generation and escalation

**Agent 2: Schema Evolution Handler**
- Detect schema changes across systems
- Impact analysis for downstream dependencies
- Generate migration code automatically
- Update documentation

**Agent 3: Compliance Checker**
- PII detection and classification
- Regulatory validation (GDPR, BCBS 239)
- Audit trail generation
- Auto-remediation suggestions

**Agent 4: Pipeline Orchestrator**
- Monitor Airflow DAGs in real-time
- Detect and diagnose failures
- Root cause analysis
- Auto-recovery or intelligent escalation

**Exercise:** Run all 4 agents on sample banking data

📖 **[Sample Agents: 2.6-sample-data-agents.md](./2.6-sample-data-agents.md)** *(Coming Soon)*

---

### 2.7 Phase 2 Assessment (4 hours)

**Challenge: Multi-Agent Regulatory Reporting System**

**Scenario:** Build an autonomous regulatory reporting pipeline

**System Components:**
- **Agent 1:** Data extraction and validation from multiple sources
- **Agent 2:** Transformation and aggregation with business rules
- **Agent 3:** Compliance checks and regulatory validation
- **Agent 4:** Report generation and audit trail

**Requirements:**
- Multi-agent coordination with shared context
- Memory persistence using Redis
- Security guardrails and access controls
- Comprehensive monitoring and logging
- Graceful failure handling and recovery

**Deliverables:**
- Working multi-agent system
- Test results demonstrating correctness
- Security and compliance documentation
- 15-minute demo presentation

**Assessment Criteria:**
- Functionality (40%)
- Code quality and architecture (25%)
- Security & compliance (20%)
- Documentation (10%)
- Presentation (5%)

📖 **[Assessment: 2.7-assessment.md](./2.7-assessment.md)** *(Coming Soon)*

---

## Prerequisites

Before starting Phase 2, you must have:
- ✅ Completed Phase 1 and passed the assessment
- ✅ Working development environment
- ✅ Understanding of agent architecture
- ✅ Experience with Redis and vector databases
- ✅ Built at least one agent successfully

---

## Time Breakdown

| Section | Time | Type |
|---------|------|------|
| 2.1 Design Patterns | 6 hrs | Concept + Labs |
| 2.2 MCP & Tool Integration | 5 hrs | Concept + Labs |
| 2.3 Reasoning & Planning | 4 hrs | Concept + Labs |
| 2.4 Security by Design | 4 hrs | Concept + Labs |
| 2.5 Evaluation & Monitoring | 4 hrs | Concept + Labs |
| 2.6 Sample Data Agents | 8 hrs | Hands-on Projects |
| 2.7 Assessment | 4 hrs | Multi-Agent Project |
| **Total** | **35 hrs** | |

---

## Learning Outcomes

After completing Phase 2, you will be able to:

✅ Apply agentic design patterns (Reflection, Tool Use, Planning)
✅ Build MCP servers for standardized tool integration
✅ Integrate agents with data engineering ecosystem
✅ Implement advanced reasoning and planning algorithms
✅ Apply security by design principles
✅ Build PII detection and compliance validation systems
✅ Evaluate and monitor agent performance
✅ Create production-ready data engineering agents
✅ Coordinate multiple agents for complex workflows

---

## Key Concepts

### Design Patterns (Andrew Ng Framework)
- **Reflection:** Self-critique and improvement
- **Tool Use:** Safe execution with error handling
- **Planning:** Task decomposition and sequencing
- **Multi-Agent:** Distributed coordination

### MCP (Model Context Protocol)
- Standardized interfaces for tools and memory
- Enterprise-grade integration patterns
- Secure tool execution

### Security & Compliance
- Threat modeling for banking
- PII protection and data masking
- Audit trails and explainability
- Regulatory compliance (GDPR, BCBS 239, SOX)

---

## Practical Applications

### Banking Use Cases Covered:

**Data Quality:**
- Automated data profiling
- Anomaly detection
- Quality scoring and monitoring

**Compliance:**
- PII detection and classification
- Regulatory validation
- Audit trail generation

**Pipeline Operations:**
- Self-healing pipelines
- Root cause analysis
- Intelligent escalation

**Data Governance:**
- Schema evolution tracking
- Impact analysis
- Automated documentation

---

## Getting Started

👉 **Prerequisites Check:**
1. Completed Phase 1? ✓
2. Environment working? ✓
3. Built a data quality agent? ✓

👉 **Ready to build?** Start with [2.1 Design Patterns](./2.1-design-patterns.md)

---

## Support

If you encounter issues:
1. Review Phase 1 materials for foundational concepts
2. Check the main [README.md](../README.md) for technical setup
3. Contact course support: [Contact information]

---

## What's Next?

After completing Phase 2 and passing the assessment:
- 🚀 Move to [Phase 3: Production](../phase-3-production/README.md)
- 📦 Deploy agents to production environments
- 🏗️ Build advanced multi-agent systems
- 🎯 Complete your capstone project

---

**Progress Tracking:**
- [ ] 2.1 Design Patterns
- [ ] 2.2 MCP & Tool Integration
- [ ] 2.3 Reasoning & Planning
- [ ] 2.4 Security by Design
- [ ] 2.5 Evaluation & Monitoring
- [ ] 2.6 Sample Data Agents
- [ ] 2.7 Phase 2 Assessment

---

[← Back to Phase 1](../phase-1-foundations/README.md) | [Main](../README.md) | [Next: Phase 3 →](../phase-3-production/README.md)
