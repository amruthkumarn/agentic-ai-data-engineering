# Agentic AI for Data Engineers - Banking IT Data Chapter

**Progressive 3-Phase Learning Path**

**Target Audience:** Data Engineers (Banking IT)
**Focus:** Practical, hands-on implementation
**Vector DB:** Redis
**Duration:** 7 weeks total

---

## 📋 Table of Contents

- [Overview](#overview)
- [3-Phase Learning Structure](#3-phase-learning-structure)
- [Phase 1: Foundations](#phase-1-foundations-2-weeks)
- [Phase 2: Build](#phase-2-build-3-weeks)
- [Phase 3: Production](#phase-3-production-2-weeks)
- [Course Logistics](#course-logistics)
- [What Students Will Learn](#what-students-will-learn)

---

## Overview

This course provides a **progressive, hands-on learning path** for Data Engineers in Banking IT to master **Agentic AI** - autonomous AI systems that perceive, reason, act, and learn.

### What is Agentic AI?

Agentic AI systems are autonomous agents that:
- 👁️ **Perceive:** Gather and understand context from multiple data sources
- 🧠 **Reason:** Use chain-of-thought and planning to solve complex problems
- 🛠️ **Act:** Execute tasks using tools (databases, APIs, code)
- 📚 **Learn:** Improve through feedback loops and memory

### Why This Course?

**Banking-Specific Focus:**
- ✅ Hands-on labs with runnable code
- ✅ **Compliance-first** approach (GDPR, BCBS 239, SOX)
- ✅ **Security by design** for financial data
- ✅ Production-ready patterns
- ✅ Real banking use cases (data quality, compliance, pipeline automation)

**Progressive Learning:**
- 📚 Phase 1: Setup and understand fundamentals
- 🏗️ Phase 2: Build agentic workflows and patterns
- 🚀 Phase 3: Deploy production systems

---

## 3-Phase Learning Structure

```
┌─────────────────────────────────────────────────────────┐
│  PHASE 1: FOUNDATIONS (Setup & Understand)             │
│  Duration: 2 weeks                                      │
│  Goal: Understand agentic AI and run first agents      │
│                                                         │
│  ✅ What/Why/How of Agentic AI in Data Engineering    │
│  ✅ Setup environment and run first agent              │
│  ✅ Core architecture components                       │
│  ✅ Memory, Vector DB (Redis), and context            │
│  ✅ Assessment: Build a simple data quality agent      │
└─────────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│  PHASE 2: BUILD (Agent Workflows & Patterns)           │
│  Duration: 3 weeks                                      │
│  Goal: Build production-ready agentic workflows        │
│                                                         │
│  🏗️ Design patterns (Reflection, Tool Use, Planning)  │
│  🔧 MCP & tool integration                             │
│  🧠 Reasoning and planning loops                       │
│  🔒 Security by design                                 │
│  📊 Evaluation & monitoring                            │
│  💪 Challenge: Build sample data agents                │
└─────────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│  PHASE 3: PRODUCTION (Real-World Project)              │
│  Duration: 2 weeks                                      │
│  Goal: Build and deploy production agent system        │
│                                                         │
│  🚀 Multi-agent systems                                │
│  🎯 Capstone project (choose domain)                   │
│  📈 Production deployment                              │
│  🔍 Monitoring and observability                       │
│  📝 Documentation and handoff                          │
└─────────────────────────────────────────────────────────┘
```

---

## PHASE 1: FOUNDATIONS (2 weeks)

**📂 Location:** `/phase-1-foundations/`
**⏱️ Time:** 16 hours total
**🎯 Goal:** Understand concepts and run your first agents

### 1.1 Introduction to Agentic AI (2 hours)

**Concept (30 min):**
- What is Agentic AI vs Traditional AI, rule-based, generative AI
- Why Data Engineering needs agents (complexity, scale, self-healing)
- Agentic philosophy: "perceive, reason, act, learn"
- Banking use cases: data quality, compliance, pipeline monitoring

**Hands-On Lab (90 min):**
```python
# Lab: Run your first agent
# - Install LangChain
# - Set up OpenAI/Azure OpenAI API
# - Run a simple agent that analyzes a CSV file
# - See it reason and make decisions
```

**Exercise:** Run agent on sample banking transaction data, observe how it identifies data quality issues

---

### 1.2 Environment Setup (2 hours)

**Setup (90 min):**
```bash
# Install Python dependencies
pip install langchain langgraph openai redis pymongo

# Set up Redis (vector DB)
docker run -d -p 6379:6379 redis/redis-stack-server

# Verify installation
python verify_setup.py
```

**Lab (30 min):**
- Connect to Redis
- Store and retrieve vectors
- Test embedding generation

---

### 1.3 Core Architecture Components (4 hours)

**Session 1.3.1: Agent Architecture (2 hours)**

**Concept (45 min):**
- **Perception:** How agents ingest data (CSV, databases, APIs)
- **Reasoning:** Chain-of-thought, planning loops
- **Action:** Tool execution (SQL queries, API calls)
- **Learning:** Feedback loops and memory

**Hands-On (75 min):**
```python
# Lab: Build a modular agent
# - Create perception module (read Delta table)
# - Add reasoning (identify schema changes)
# - Implement action (log findings)
# - Simple learning (store patterns in Redis)
```

**Session 1.3.2: Memory & Context Management (2 hours)**

**Concept (30 min):**
- Short-term vs long-term memory
- Context window management
- Memory for data lineage and audit trails

**Hands-On (90 min):**
```python
# Lab: Implement agent memory with Redis
# - Store conversation history
# - Retrieve relevant context
# - Build data quality check agent with memory
# - Agent remembers previous quality issues
```

**Banking Context:** Storing compliance decisions and audit trails

---

### 1.4 Vector Databases with Redis (3 hours)

**Concept (45 min):**
- Embeddings and semantic similarity
- Redis as vector database
- Indexing strategies for data engineering use cases

**Hands-On (135 min):**
```python
# Lab 1: Vector search for data catalogs (60 min)
# - Embed table schemas and descriptions
# - Store in Redis
# - Semantic search: "find tables with customer PII"

# Lab 2: RAG for data documentation (75 min)
# - Build knowledge base from data docs
# - Agent retrieves relevant patterns
# - Answer: "How do we handle late-arriving data?"
```

---

### 1.5 Phase 1 Assessment (3 hours)

**Project: Build a Data Quality Agent**

Requirements:
- Read a Delta table
- Identify data quality issues (nulls, duplicates, schema drift)
- Store findings in Redis (with memory)
- Generate quality report
- Use chain-of-thought reasoning

**Deliverables:**
- Working Python code
- Test with sample banking transaction data
- Documentation of agent decisions

**Pass criteria:** Agent correctly identifies 3+ quality issues and explains reasoning

---

## PHASE 2: BUILD (3 weeks)

**📂 Location:** `/phase-2-build/`
**⏱️ Time:** 35 hours total
**🎯 Goal:** Build production-ready agentic workflows

### 2.1 Design Patterns (6 hours)

**Session 2.1.1: Reflection Pattern (2 hours)**

**Concept (30 min):**
- Self-evaluation and improvement
- Critique and refine outputs
- Andrew Ng's Agentic AI patterns

**Hands-On (90 min):**
```python
# Lab: Data validation agent with reflection
# - Generate validation SQL
# - Reflect: "Is this SQL correct?"
# - Improve and retry
# - Compare results with/without reflection
```

**Session 2.1.2: Tool Use Pattern (2 hours)**

**Concept (30 min):**
- Safe tool execution
- Error handling and retries
- Banking context: controlled execution

**Hands-On (90 min):**
```python
# Lab: Agent with multiple tools
# - Tool 1: Query Snowflake
# - Tool 2: Check data quality
# - Tool 3: Send Slack alert
# - Agent decides which tools to use
```

**Session 2.1.3: Planning Pattern (2 hours)**

**Concept (30 min):**
- Task decomposition
- Multi-step workflows
- Planning loops

**Hands-On (90 min):**
```python
# Lab: Data migration planning agent
# - Given: source and target schemas
# - Agent plans migration steps
# - Generates transformation code
# - Self-validates plan
```

---

### 2.2 MCP & Tool Integration (5 hours)

**Session 2.2.1: Model Context Protocol (2.5 hours)**

**Concept (45 min):**
- MCP architecture
- Standardized tool interfaces
- Why MCP for enterprise

**Hands-On (105 min):**
```python
# Lab: Build MCP server for database operations
# - Create MCP server
# - Expose SQL execution tool
# - Connect agent to MCP server
# - Agent uses standardized protocol
```

**Session 2.2.2: Tool Integration (2.5 hours)**

**Hands-On (150 min):**
```python
# Lab: Integrate with data engineering tools
# - Great Expectations (data quality)
# - dbt (transformations)
# - Airflow API (pipeline orchestration)
# - Agent coordinates across tools
```

**Banking Context:** Integration with core banking systems, data warehouses

---

### 2.3 Reasoning & Planning (4 hours)

**Concept (45 min):**
- Chain-of-thought prompting
- ReAct pattern (Reasoning + Acting)
- Planning algorithms

**Hands-On Lab 1 (90 min):**
```python
# Lab: Schema migration reasoning agent
# - Compare source/target schemas
# - Use chain-of-thought to plan transformations
# - Generate PySpark code
# - Explain each decision
```

**Hands-On Lab 2 (105 min):**
```python
# Lab: Self-healing pipeline agent
# - Monitor pipeline failures
# - Reason about root cause
# - Plan remediation steps
# - Execute fixes
# - Learn from failures
```

---

### 2.4 Security by Design (4 hours)

**Concept (60 min):**
- Threat model for banking agentic systems
- PII protection and data masking
- Access control and audit logging
- Prompt injection prevention
- Compliance: GDPR, BCBS 239, SOX

**Hands-On Lab (120 min):**
```python
# Lab 1: PII detection agent (60 min)
# - Scan data for PII
# - Classify sensitivity
# - Recommend masking strategies

# Lab 2: Security guardrails (60 min)
# - Implement input validation
# - Add audit logging
# - Test prompt injection attempts
# - Verify compliance checks
```

**Banking Context:** Production security checklist

---

### 2.5 Evaluation & Monitoring (4 hours)

**Concept (45 min):**
- Agent performance metrics (accuracy, cost, latency)
- Testing strategies
- Observability and debugging

**Hands-On Lab (135 min):**
```python
# Lab 1: Evaluation framework (75 min)
# - Create test cases for data quality agent
# - Measure accuracy
# - Track LLM costs
# - Performance benchmarking

# Lab 2: Monitoring dashboard (60 min)
# - LangSmith integration
# - Track agent decisions
# - Alert on anomalies
# - Cost tracking
```

---

### 2.6 Sample Data Agents (8 hours)

**Build 4 production-ready agents:**

**Agent 1: Data Quality Monitor (2 hours)**
```python
# Automated profiling and anomaly detection
# Self-healing quality checks
# Alert generation
```

**Agent 2: Schema Evolution Handler (2 hours)**
```python
# Detect schema changes
# Assess impact
# Generate migration code
# Update downstream dependencies
```

**Agent 3: Compliance Checker (2 hours)**
```python
# PII detection
# Regulatory validation (GDPR, BCBS 239)
# Audit trail generation
# Auto-remediation suggestions
```

**Agent 4: Pipeline Orchestrator (2 hours)**
```python
# Monitor Airflow DAGs
# Detect failures
# Root cause analysis
# Auto-recovery or escalation
```

**Exercise:** Run all 4 agents on sample banking data

---

### 2.7 Phase 2 Assessment (4 hours)

**Challenge: Build a Multi-Agent System**

**Scenario:** Regulatory reporting pipeline
- Agent 1: Data extraction and validation
- Agent 2: Transformation and aggregation
- Agent 3: Compliance checks
- Agent 4: Report generation and audit

**Requirements:**
- Multi-agent coordination
- Memory and context sharing (Redis)
- Security guardrails
- Monitoring and logging
- Handle failures gracefully

**Deliverables:**
- Working multi-agent system
- Test results
- Documentation
- Demo presentation

---

## PHASE 3: PRODUCTION (2 weeks)

**📂 Location:** `/phase-3-production/`
**⏱️ Time:** 32 hours total
**🎯 Goal:** Deploy production agentic system

### 3.1 Production Deployment (6 hours)

**Session 3.1.1: Deployment Patterns (3 hours)**

**Concept (60 min):**
- Batch vs real-time agents
- Scaling and load balancing
- CI/CD for agentic systems

**Hands-On (120 min):**
```python
# Lab: Deploy agent to production
# - Containerize with Docker
# - Deploy to Kubernetes
# - Set up monitoring (Prometheus, Grafana)
# - Load testing
```

**Session 3.1.2: Observability (3 hours)**

**Hands-On (180 min):**
```python
# Lab: Production observability
# - LangSmith for tracing
# - Prometheus metrics
# - Grafana dashboards
# - Alert configuration
# - Incident response runbook
```

---

### 3.2 Advanced Multi-Agent Systems (4 hours)

**Concept (45 min):**
- Agent communication protocols
- Coordination patterns
- Error handling across agents

**Hands-On (135 min):**
```python
# Lab: Build agent mesh
# - 5+ specialized agents
# - Message passing
# - Distributed task execution
# - Failure recovery
```

**Example:** Data mesh with federated governance agents

---

### 3.3 Capstone Project (20 hours)

**Choose one domain:**

1. **Regulatory Reporting System**
   - Automated compliance report generation
   - Multi-source data integration
   - Validation and audit trail

2. **Data Migration Engine**
   - Schema analysis and mapping
   - Code generation
   - Quality validation
   - Rollback capability

3. **Self-Healing Data Pipeline**
   - Continuous monitoring
   - Anomaly detection
   - Auto-remediation
   - Learning from incidents

4. **Data Catalog & Discovery**
   - Automated metadata extraction
   - Semantic search
   - Lineage tracking
   - Data quality scoring

**Project Requirements:**
- Multi-agent architecture
- Production-ready code
- Security and compliance
- Monitoring and observability
- Complete documentation
- 30-minute demo presentation

**Assessment Criteria:**
- Functionality (40%)
- Code quality (20%)
- Security & compliance (20%)
- Documentation (10%)
- Presentation (10%)

---

### 3.4 Future Directions (2 hours)

**Topics:**
- Self-organizing agent ecosystems
- Agentic interoperability (MCP evolution)
- Continuous learning pipelines
- Industry trends and research

**Discussion:** How agentic AI will transform data engineering in banking

---

## Course Logistics

### Prerequisites

**Required:**
- Python (intermediate level)
- SQL and database knowledge
- Understanding of data pipelines (ETL/ELT concepts)
- REST APIs and JSON
- Git basics

**Nice to have:**
- Experience with PySpark
- Cloud platform knowledge (AWS/Azure/GCP)
- Docker and containerization

---

### Technical Stack

**Core Technologies:**
- Python 3.10+
- LangChain / LangGraph
- OpenAI API / Azure OpenAI
- Redis (vector database)

**Data Engineering Tools:**
- PySpark (for data examples)
- Great Expectations (data quality)
- dbt (transformations)
- Airflow (orchestration)

**Deployment & Monitoring:**
- Docker
- Kubernetes
- LangSmith (observability)
- Prometheus & Grafana

---

### Time Commitment

- **Phase 1:** 16 hours (2 weeks, ~8 hrs/week)
- **Phase 2:** 35 hours (3 weeks, ~12 hrs/week)
- **Phase 3:** 32 hours (2 weeks, ~16 hrs/week)
- **Total:** ~83 hours over 7 weeks

---

### Assessment

- **Phase 1 Assessment:** 20%
- **Phase 2 Assessment:** 30%
- **Capstone Project:** 50%
- **Passing Score:** 70%

---

### Deliverables Per Student

✅ Phase 1: Data quality agent
✅ Phase 2: Multi-agent system
✅ Phase 3: Production capstone project
✅ All code in Git repository
✅ Documentation and demo

---

## What Students Will Learn

By the end of this course, students will be able to:

✅ Understand agentic AI architecture and design patterns
✅ Build agents that reason, plan, and act autonomously
✅ Implement memory and context management with Redis
✅ Integrate agents with data engineering tools via MCP
✅ Apply security and compliance by design
✅ Evaluate and monitor agent performance
✅ Deploy production-ready multi-agent systems
✅ Build 4+ sample data agents for banking use cases
✅ Complete real-world capstone project

---

## Banking Use Cases Covered

**Data Quality & Governance:**
- Automated data profiling and quality monitoring
- Schema evolution detection and impact analysis
- Data lineage tracking and documentation

**Compliance & Security:**
- PII detection and data masking
- Regulatory validation (GDPR, BCBS 239, SOX)
- Audit trail generation

**Pipeline Automation:**
- Self-healing data pipelines
- Intelligent pipeline orchestration
- Root cause analysis and auto-remediation

**Data Operations:**
- Automated data migration and transformation
- Data catalog and semantic search
- Regulatory reporting automation

---

## Getting Started

### Setup Instructions

1. **Clone this repository:**
```bash
git clone <repository-url>
cd agentic-ai-data-engineering
```

2. **Start with Phase 1:**
```bash
cd phase-1-foundations
cat README.md
```

3. **Follow the progressive learning path:**
   - Complete Phase 1 before moving to Phase 2
   - Complete all labs and exercises
   - Pass assessments with 70% or higher

---

## Repository Structure

```
agentic-ai-data-engineering/
├── README.md                          # This file - Course overview
│
├── phase-1-foundations/               # Phase 1: Foundations
│   ├── README.md                      # Phase 1 overview
│   ├── 1.1-introduction.md
│   ├── 1.2-environment-setup.md
│   ├── 1.3-core-architecture.md
│   ├── 1.4-vector-db-redis.md
│   └── 1.5-assessment.md
│
├── phase-2-build/                     # Phase 2: Build
│   ├── README.md                      # Phase 2 overview
│   ├── 2.1-design-patterns.md
│   ├── 2.2-mcp-tool-integration.md
│   ├── 2.3-reasoning-planning.md
│   ├── 2.4-security-by-design.md
│   ├── 2.5-evaluation-monitoring.md
│   ├── 2.6-sample-data-agents.md
│   └── 2.7-assessment.md
│
├── phase-3-production/                # Phase 3: Production
│   ├── README.md                      # Phase 3 overview
│   ├── 3.1-production-deployment.md
│   ├── 3.2-multi-agent-systems.md
│   ├── 3.3-capstone-project.md
│   └── 3.4-future-directions.md
│
└── labs/                              # Lab code and examples
    └── README.md                      # Lab instructions
```

---

## Support & Resources

### Official Resources

- **LangChain Documentation:** https://python.langchain.com/docs/
- **LangGraph Documentation:** https://langchain-ai.github.io/langgraph/
- **Redis Vector Search:** https://redis.io/docs/stack/search/reference/vectors/
- **Model Context Protocol:** https://modelcontextprotocol.io/

### Banking Compliance

- **GDPR:** https://gdpr.eu/
- **BCBS 239:** https://www.bis.org/publ/bcbs239.htm
- **SOX Compliance:** https://www.sec.gov/sox

### Internal Support

- **Questions:** [Internal Slack channel or email]
- **Issues:** [Internal issue tracker]
- **Training Sessions:** [Schedule link]

---

## Contributing

This course is maintained by the **Banking IT Data Engineering Chapter**.

### How to Contribute

1. Report issues or suggestions
2. Submit pull requests with improvements
3. Share real-world examples
4. Update labs and exercises

---

## License

**Internal Use Only** - Banking IT Department

This course material contains proprietary information and is intended solely for use by authorized personnel within the Banking IT organization.

---

## Contact

**Course Maintainer:** Banking IT - Data Chapter
**Support:** [Contact information]

---

**Ready to get started?**

👉 **[Begin Your Journey: Phase 1 - Foundations](./phase-1-foundations/README.md)**

---

**Version:** 1.0
**Last Updated:** 2025-10-24
