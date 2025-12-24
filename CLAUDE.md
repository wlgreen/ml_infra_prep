# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is an **Obsidian-based knowledge vault** for ML infrastructure interview preparation, targeting **Staff/Principal (L6/L7) engineering roles**. This is NOT a code repository—it contains only markdown documentation organized as study materials.

**Purpose**: Comprehensive study materials for ML systems interviews covering production-grade ML infrastructure from data ingestion to serving.

**Target audience**: ML engineers preparing for Staff+ (L6/L7) system design interviews at companies like Meta, Google, Netflix, Uber.

**Estimated study time**: 40-60 hours for comprehensive coverage

---

## Repository Structure

The repository uses a **numbered directory structure (01-12)** representing the ML lifecycle:

```
/Users/leo/ml_infra_prep/
├── 00-index.md                    # Main entry point, navigation hub
├── 01-mental-models/              # System thinking frameworks
├── 02-data-layer/                 # Data ingestion, quality, time semantics
├── 03-features/                   # Feature engineering, feature stores
├── 04-training/                   # Distributed training, GPU efficiency
├── 05-evaluation/                 # Offline vs online metrics, A/B testing
├── 06-serving/                    # Model serving, latency optimization
├── 07-retrieval-ranking/          # Multi-stage funnels, ANN search
├── 08-experimentation/            # A/B testing infrastructure
├── 09-benchmarking/               # Performance testing
├── 10-reliability/                # SLIs/SLOs, failure modes
├── 11-system-evolution/           # Technical debt, migrations
├── 12-interview-prep/             # Answer frameworks, practice questions
├── templates/                     # (Empty directory for future templates)
└── .obsidian/                     # Obsidian configuration
```

**File organization within each domain**:
- `README.md` - Section overview, core topics, interview anti-patterns
- `deep-dive-topic.md` - Detailed technical content on specific topics

---

## Navigation

**Start here**: `/Users/leo/ml_infra_prep/00-index.md`

The index provides:
- System overview diagrams (offline path, online path, experimentation loop)
- Critical system boundaries where failures occur
- 12 core knowledge domains with links to detailed notes
- 8-week study plan
- Interview insights and anti-patterns

**Internal linking**:
- Uses Obsidian wiki-style syntax: `[[filename|display text]]`
- Example: `[[offline-vs-online-metrics|Offline vs Online Metrics]]`

**Visual indicators in content**:
- 📊 = Contains diagrams or visual explanations
- ⚡ = High-frequency interview topic
- 🔥 = Common failure mode discussed
- 🎯 = Staff-level depth marker

---

## Content Patterns

Each domain follows a consistent structure:

### README.md Pattern
1. **"Why This Matters for Staff+ Interviews"** - Context on interview relevance
2. **Core Topics** - Links to deep-dive files with topic markers (⚡🔥🎯)
3. **Interview Anti-Patterns** - What NOT to say (❌) vs Staff-level thinking (✅)
4. **Common Failure Modes** - Real production issues (marked with 🔥)
5. **What Distinguishes Levels** - Senior vs Staff vs Principal expectations
6. **Key Takeaways** - Summary points + staff-level principle

### Deep-Dive File Pattern
1. **Problem statement** - "The problem: ..." or "Core insight: ..."
2. **Technical details** - Concrete examples with numbers/code
3. **Failure modes / Common mistakes** - What breaks in production
4. **Solutions / Patterns** - How to prevent/fix issues
5. **Interview deep-dive questions** - Example Q&A with weak vs strong answers
6. **Key takeaways** - Summary + staff-level principle

---

## Writing Style and Conventions

**Tone**: Direct, quantitative, interview-focused
- Uses concrete numbers (latency ms, QPS, cost)
- Includes code examples in Python/pseudocode
- Emphasizes production reality over theory

**Level calibration**: Content explicitly distinguishes:
- **Senior (L5)**: Knows tools, designs components, happy path
- **Staff (L6)**: Systems thinking, quantified tradeoffs, failure modes, operational maturity
- **Principal (L7)**: Architectural vision, organizational impact, long-term thinking

**Common phrases**:
- "Staff-level insight: ..." - Core principle for this topic
- "What interviewers test: ..." - Interview evaluation criteria
- "Staff-level principle: ..." - Concluding insight in each file

---

## Technology Stack

**No code or build tools** - This is a pure documentation repository:
- No package.json, Makefile, requirements.txt
- No programming language runtimes
- No build/test/run commands

**Obsidian integration**:
- Designed for Obsidian's bidirectional linking and graph view
- Can be read with any markdown viewer
- Best experience in Obsidian

---

## Common Operations

### Reading and Navigation
1. Start with `00-index.md` for overview
2. Follow numbered sequence (01→12) for learning
3. Use internal links for deep dives on specific topics
4. Focus on ⚡ markers for high-frequency interview topics
5. Review 🔥 sections for common failure modes

### Modifying Content
When adding or editing notes:
1. **Follow existing patterns**: Use the README and deep-dive structure outlined above
2. **Maintain consistency**: Include problem statement, technical details, failure modes, key takeaways
3. **Link bidirectionally**: When creating new files, add links from related existing files
4. **Mark appropriately**: Use ⚡🔥🎯 markers to indicate importance/frequency
5. **Calibrate to level**: Explicitly show Senior vs Staff vs Principal expectations
6. **Use concrete examples**: Include numbers, code, real-world scenarios
7. **Staff-level principle**: End each deep-dive with a concise principle

### Study Plan Execution
The 8-week study plan in `00-index.md` recommends:
- **Week 1-2**: Mental Models + Data Layer + Features
- **Week 3-4**: Training + Serving + Retrieval/Ranking
- **Week 5-6**: Experimentation + Reliability + System Evolution
- **Week 7-8**: Interview Prep + Mock interviews
- **Ongoing**: Review Evaluation and Benchmarking concepts

---

## High-Level Architecture Concepts

**The ML System Mental Model** (from 00-index.md):

Three main flows:

1. **Offline Path (Batch)**:
   ```
   Raw Data → Data Processing → Feature Engineering → Training → Evaluation
   ```

2. **Online Path (Real-time)**:
   ```
   User Request → Feature Fetch → Inference → Response
   ```

3. **Experimentation Loop**:
   ```
   A/B Tests ↔ Metrics Analysis ↔ Model Comparison ↔ Iteration
   ```

**Critical Boundaries** (where systems fail):
- Offline/Online → Training-serving skew
- Data/Model → Leakage, temporal validity
- Evaluation/Production → Offline metrics ≠ online impact
- Development/Production → Reproducibility issues
- Model/Infrastructure → Resource constraints

---

## Key Topics by Domain

**High-frequency interview topics** (marked with ⚡):
1. Point-in-time correctness (03-features)
2. Training-serving skew (03-features)
3. Offline vs online metrics (05-evaluation)
4. Regression detection (05-evaluation)
5. Multi-stage funnel architecture (07-retrieval-ranking)
6. ANN search (07-retrieval-ranking)
7. Load testing (09-benchmarking)
8. Cost-performance tradeoffs (09-benchmarking)
9. Migration strategies (11-system-evolution)
10. Technical debt patterns (11-system-evolution)

**Common failure modes** (marked with 🔥):
- Training-serving skew causing metric divergence
- Offline-online metric misalignment
- Data quality degradation
- Retrieval bottlenecks limiting ranking quality
- Latency regressions from infrastructure changes
- Rewrite-from-scratch projects failing

---

## Interview Framework

The repository teaches a **5-part answer framework** (from 12-interview-prep):

1. **Clarify**: Ask questions about scale, requirements, constraints
2. **Architecture**: High-level system design with clear boundaries
3. **Deep-dive**: Technical details on 2-3 components
4. **Tradeoffs**: Cost-benefit analysis of alternatives
5. **Operations**: Monitoring, debugging, rollout strategies

**Distinguishing Staff from Senior**:
- Senior: Discusses tools and happy path
- Staff: Discusses systems, tradeoffs, failure modes, operations

---

## Notes for Claude Code

When assisting with this repository:

1. **This is NOT a software project** - No need to suggest build tools, testing frameworks, or code linters
2. **Maintain the structure** - Follow the 01-12 numbered organization and consistent file patterns
3. **Preserve the style** - Keep the interview-focused, quantitative, production-oriented tone
4. **Obsidian linking** - Use `[[filename|text]]` syntax for internal links
5. **Level calibration** - Always distinguish Senior/Staff/Principal expectations
6. **Concrete examples** - Include numbers (latency, cost, QPS) in any new content
7. **Staff-level principles** - End deep-dives with concise, actionable principles

---

## Success Metrics

After working through this vault, users should be able to:

1. Design complete ML systems end-to-end with clear component boundaries
2. Articulate tradeoffs quantitatively across the stack
3. Identify failure modes proactively and design mitigations
4. Connect ML properties to infrastructure decisions
5. Demonstrate operational maturity in monitoring, debugging, deployment
6. Communicate at Staff level with appropriate depth and breadth

---

**Last Updated**: 2025-12-18
**Target Level**: Staff (L6) / Principal (L7)
**Content Status**: Complete (all 12 domains with deep-dive files)
