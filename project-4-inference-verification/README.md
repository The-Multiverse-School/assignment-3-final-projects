# Project 4: Inference-Time Verification Architecture

**Difficulty:** Hard | **Time:** 12-15 hours | **Points:** 100

---

## Problem Statement

LLMs hallucinate citations **during reasoning**, not just in final output:

**Example conversation:**
```
Human: Research nuclear winter effects

Claude (thinking): "Let me check... Robock 2007 says -50°C drop..."
[This is WRONG - Robock 2007 says -15 to -25°C]

Claude: Based on Robock 2007, nuclear winter causes -50°C temperature drop.
```

**Problem:** By the time Claude outputs the response, the hallucination is baked in.

**Current detection:** Post-hoc verification (check citations AFTER response)
**Desired:** Mid-reasoning verification (check citations WHILE thinking)

**Your task:** Design architecture for inference-time verification + build proof-of-concept.

---

## What You'll Build

### 1. Architecture Proposal

Detailed system design for preventing citation hallucinations during LLM reasoning.

### 2. Proof-of-Concept Implementation

Working prototype demonstrating feasibility.

### 3. Evaluation

Measure: Does it reduce hallucinations compared to baseline?

---

## Deliverables

### 1. Architecture Document (30 points)

**File:** `ARCHITECTURE.md`

**Required sections:**

#### 1.1: Problem Analysis
- Why post-hoc verification fails
- Where hallucinations occur in reasoning process
- Requirements for real-time verification

#### 1.2: Proposed Architecture

**Diagram + explanation:**
```
┌─────────────────────────────────────┐
│   LLM Reasoning Process             │
│                                     │
│   1. User query                     │
│   2. [CHECKPOINT] Retrieve context  │
│   3. Draft reasoning                │
│   4. [CHECKPOINT] Verify citations  │  ← YOUR ARCHITECTURE HERE
│   5. [IF FAIL] Re-reason            │
│   6. Final output                   │
└─────────────────────────────────────┘
```

**Key design decisions:**
- Where to insert verification checkpoints?
- How to pause/resume LLM reasoning?
- What to do on verification failure?
- Performance trade-offs?

#### 1.3: Technical Feasibility

- Which LLM features enable this? (tool use, chain-of-thought, etc.)
- What are the limitations?
- Estimated latency impact?

#### 1.4: Implementation Plan

- Phase 1: Proof-of-concept (your deliverable)
- Phase 2: Production integration
- Phase 3: Optimization

### 2. Proof-of-Concept Implementation (40 points)

**File:** `verify_inference.py` or `verify_inference.ts`

**Goal:** Demonstrate that mid-reasoning verification is possible.

**Approach options:**

**Option A: Tool-Based Verification (Recommended)**
```python
# LLM has a "verify_claim" tool it can call mid-reasoning

User: "Research nuclear winter effects"

LLM: <thinking>
  I should look up nuclear winter research.
  Let me verify my knowledge first.
  [Calls verify_claim("Robock 2007 says -50°C drop")]

Tool response: INCORRECT - Robock 2007 says -15 to -25°C

LLM: <corrected thinking>
  I was wrong. Let me use the verified data.
  Robock 2007 reports -15 to -25°C drop.
```

**Option B: Chain-of-Thought with Verification**
```python
# Force LLM to cite sources in reasoning, verify each citation

System prompt:
"After each factual claim, cite source in brackets [Source: ...].
 Before finalizing, you MUST call verify_citations() tool."
```

**Option C: Multi-Agent Approach**
```python
# Agent 1: Makes claims
# Agent 2: Verifies claims
# Agent 3: Synthesizes verified info

Agent 1: "Nuclear winter causes -50°C drop (Robock 2007)"
Agent 2: "VERIFICATION FAILED - Robock 2007 says -15 to -25°C"
Agent 3: "Using verified data: -15 to -25°C per Robock 2007"
```

**Choose ONE approach and implement it.**

### 3. Evaluation (20 points)

**File:** `evaluation.md`

**Experiment design:**

**Baseline:** LLM without verification
**Treatment:** LLM with your inference-time verification

**Test on 10 research questions:**
1. Ask questions about nuclear winter, climate tipping points, AI scaling laws
2. Record: Number of hallucinated citations
3. Compare: Baseline vs Treatment

**Expected results table:**
| Question | Baseline Hallucinations | Treatment Hallucinations | Improvement |
|----------|------------------------|--------------------------|-------------|
| Nuclear winter temp | 1 (-50°C claim) | 0 | 100% |
| Climate tipping 2°C | 0 | 0 | N/A |
| AI scaling laws | 2 (wrong dates) | 1 | 50% |
| ... | ... | ... | ... |
| **TOTAL** | 8 | 2 | **75% reduction** |

### 4. Discussion (5 points)

**File:** `discussion.md`

**Address:**
- What worked well?
- What didn't work?
- Latency cost? (How much slower is verification?)
- Scalability? (Can this work for long reasoning chains?)
- Production readiness? (What would need to change?)

### 5. Documentation (5 points)

- **README:** How to run the proof-of-concept
- **Examples:** Sample conversations with/without verification
- **Dependencies:** What you need installed
- **Limitations:** Known issues

---

## Getting Started

### Step 1: Understand the Problem

Try this experiment:
```python
# Ask Claude (without verification):
prompt = """
Based on Robock 2007, what temperature drop does nuclear winter cause?
Important: State the EXACT number from the paper.
"""

# Often hallucinates: "-30°C" or "-50°C"
# Actual paper: "-15°C to -25°C depending on scenario"
```

### Step 2: Design Your Architecture

**Key questions:**
1. **When to verify?** After every claim? Only before final output?
2. **How to verify?** MCP server with PDF search? External API?
3. **What to do on failure?** Retry? Ask user? Use fallback?

### Step 3: Build Minimal POC

**V1:** Single-turn verification (simplest)
```python
# User asks question
# LLM generates answer WITH citations
# BEFORE returning, verify all citations
# If wrong, regenerate answer
```

**V2:** Multi-turn with tool calls
```python
# LLM can call verify_claim() tool mid-reasoning
# System prompt encourages LLM to verify uncertain claims
```

**V3:** Full architecture from proposal

---

## Hints for Implementation

### Tool-Based Verification (Recommended)

**System prompt:**
```
You have access to a verify_claim tool.

When making factual claims about research papers, you SHOULD:
1. State your claim
2. Call verify_claim(claim, source)
3. Use the verified information in your response

Example:
User: What does Robock 2007 say about temperature?

You: Let me verify this claim.
[Calls verify_claim("Robock 2007 reports -50°C drop", "Robock 2007")]

Tool: INCORRECT - Robock 2007 states -15 to -25°C range

You: Thank you for the correction. Based on Robock 2007, nuclear winter
causes a temperature drop of -15 to -25°C depending on the scenario.
```

### Verification Tool Implementation

```python
def verify_claim(claim: str, source: str) -> VerificationResult:
    """
    Use MCP PDF search to verify claim against source.

    Returns:
      - status: VERIFIED | INCORRECT | UNCLEAR
      - actual_info: What the source actually says
      - confidence: 0-100
    """
    # Search PDF for relevant passages
    results = mcp_search(query=claim, source_filter=source)

    # Use LLM to compare claim vs actual content
    verification = llm_verify(claim, results)

    return verification
```

### Success Metrics

- **Hallucination reduction:** 50%+ decrease
- **Latency impact:** <2x slower than baseline
- **False positives:** <10% (don't reject correct claims)
- **Usability:** LLM can use verification without breaking flow

---

## Evaluation Criteria

**Your project will be evaluated on:**

1. **Architecture Quality (30%)** - Thoughtful, feasible design?
2. **POC Implementation (40%)** - Does it work? Reduce hallucinations?
3. **Evaluation Rigor (20%)** - Thorough testing?
4. **Discussion (5%)** - Honest assessment of limitations?
5. **Documentation (5%)** - Can someone else run/understand it?

---

## Stretch Goals (Optional)

- **Confidence-based verification** - Only verify low-confidence claims
- **Batch verification** - Verify multiple claims at once (faster)
- **Learning from corrections** - Build database of common hallucinations
- **Visual debugging** - Show verification process in UI
- **Multi-modal verification** - Verify charts, figures, not just text

---

## Resources

- **PDF RAG MCP Server:** `mcp-servers/pdf-rag` in main repo
- **Research papers:** `/research/` in main repo
- **Claude tool use docs:** https://docs.anthropic.com/en/docs/build-with-claude/tool-use
- **Module 09:** Inference-time verification problem description

---

## Philosophical Question

**Is perfect verification possible?**

Even if you verify every claim, the LLM might:
- Misinterpret verified data
- Combine correct facts incorrectly
- Miss important caveats

Your architecture should acknowledge these limits.

---

## Questions?

Post in [GitHub Discussions](https://github.com/The-Multiverse-School/assignment-3-final-projects/discussions) with tag `[PROJECT-4]`

---

**Ready to start?** Begin with `ARCHITECTURE.md` - design before you code!
