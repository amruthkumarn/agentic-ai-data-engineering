# Phase 1: Foundations

**Duration:** 2 weeks
**Time Commitment:** 16 hours total
**Goal:** Understand agentic AI concepts and run your first agents

---

## Overview

Phase 1 introduces you to the fundamentals of Agentic AI for data engineering. You'll learn what makes AI systems "agentic," set up your development environment, and build your first autonomous agents.

By the end of Phase 1, you will have:
- ✅ Understanding of agentic AI architecture
- ✅ Fully configured development environment
- ✅ Working knowledge of Redis for vector storage
- ✅ Built your first data quality agent

---

## Learning Path

### 1.1 Introduction to Agentic AI (2 hours)

**What You'll Learn:**
- Difference between traditional AI, generative AI, and agentic AI
- Why data engineering needs autonomous agents
- Real banking use cases for agentic systems
- The "perceive, reason, act, learn" framework

**Deliverable:** Run your first agent on sample banking data

📖 **[Start Here: 1.1-introduction.md](./1.1-introduction.md)** *(Coming Soon)*

---

### 1.2 Environment Setup (2 hours)

**What You'll Learn:**
- Installing Python dependencies (LangChain, LangGraph, OpenAI)
- Setting up Redis as vector database
- Configuring API keys and authentication
- Verifying your development environment

**Deliverable:** Fully configured environment ready for agent development

📖 **[Setup Guide: 1.2-environment-setup.md](./1.2-environment-setup.md)** *(Coming Soon)*

---

### 1.3 Core Architecture Components (4 hours)

**What You'll Learn:**

**Session 1: Agent Architecture**
- Perception: Data ingestion from multiple sources
- Reasoning: Chain-of-thought and planning
- Action: Tool execution and orchestration
- Learning: Feedback loops and adaptation

**Session 2: Memory & Context Management**
- Short-term vs long-term memory
- Context window optimization
- Storing decisions for audit trails

**Deliverable:** Build a modular agent with memory

📖 **[Architecture Guide: 1.3-core-architecture.md](./1.3-core-architecture.md)** *(Coming Soon)*

---

### 1.4 Vector Databases with Redis (3 hours)

**What You'll Learn:**
- Embeddings and semantic similarity
- Redis vector search capabilities
- Building RAG (Retrieval-Augmented Generation) systems
- Semantic search for data catalogs

**Deliverable:**
- Vector search system for data catalogs
- RAG system for documentation retrieval

📖 **[Vector DB Guide: 1.4-vector-db-redis.md](./1.4-vector-db-redis.md)** *(Coming Soon)*

---

### 1.5 Phase 1 Assessment (3 hours)

**Project: Data Quality Agent**

Build a production-ready data quality agent that:
- Reads banking transaction data
- Identifies quality issues (nulls, duplicates, schema drift)
- Uses chain-of-thought reasoning
- Stores findings in Redis
- Generates quality reports

**Pass Criteria:**
- Agent identifies 3+ quality issues correctly
- Clear reasoning and explanations
- Working code with documentation

📖 **[Assessment: 1.5-assessment.md](./1.5-assessment.md)** *(Coming Soon)*

---

## Prerequisites

Before starting Phase 1, ensure you have:
- Python 3.10+ installed
- Basic Python programming knowledge
- Understanding of SQL and databases
- Familiarity with data pipelines
- Docker installed (for Redis)

---

## Technical Setup Required

You'll need:
- Python development environment (VS Code, PyCharm, etc.)
- OpenAI API key or Azure OpenAI access
- Docker for running Redis
- Git for version control
- 8GB+ RAM recommended

---

## Time Breakdown

| Section | Time | Type |
|---------|------|------|
| 1.1 Introduction | 2 hrs | Concept + Lab |
| 1.2 Environment Setup | 2 hrs | Hands-on |
| 1.3 Core Architecture | 4 hrs | Concept + Labs |
| 1.4 Vector Databases | 3 hrs | Concept + Labs |
| 1.5 Assessment | 3 hrs | Project |
| **Total** | **16 hrs** | |

---

## Learning Outcomes

After completing Phase 1, you will be able to:

✅ Explain what makes AI systems "agentic"
✅ Set up development environment for agent building
✅ Implement agent architecture components (perception, reasoning, action, learning)
✅ Use Redis for vector storage and semantic search
✅ Build RAG systems for documentation retrieval
✅ Create agents with memory and context management
✅ Apply agentic AI to data quality use cases

---

## Getting Started

👉 **Ready to begin?** Start with [1.1 Introduction to Agentic AI](./1.1-introduction.md)

---

## Support

If you encounter issues:
1. Check the main [README.md](../README.md) for general information
2. Review prerequisites and technical setup
3. Contact course support: [Contact information]

---

## What's Next?

After completing Phase 1 and passing the assessment:
- 🎯 Move to [Phase 2: Build](../phase-2-build/README.md)
- 🏗️ Learn design patterns (Reflection, Tool Use, Planning)
- 🔧 Master MCP and tool integration
- 🔒 Implement security by design

---

**Progress Tracking:**
- [ ] 1.1 Introduction to Agentic AI
- [ ] 1.2 Environment Setup
- [ ] 1.3 Core Architecture Components
- [ ] 1.4 Vector Databases with Redis
- [ ] 1.5 Phase 1 Assessment

---

[← Back to Main](../README.md) | [Next: Phase 2 →](../phase-2-build/README.md)
