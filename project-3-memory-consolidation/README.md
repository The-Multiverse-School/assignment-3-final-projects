# Project 3: Memory Consolidation Automation

**Difficulty:** Hard | **Time:** 12-15 hours | **Points:** 100

---

## Problem Statement

AI agents in the system have hierarchical memory:
- **Recent** (last 5 tasks, 5 learnings)
- **Medium-term** (older but relevant)
- **Long-term** (major insights, milestones)
- **Core** (personality-defining moments)

**Problem:** Memory grows unbounded. Manual consolidation is time-consuming.

**Example:** An agent's recent memory has 47 entries like:
```
- "Fixed typo in README.md"
- "Updated changelog"
- "Merged PR #123"
- "Responded to issue comment"
...
```

These should consolidate to:
```
- "Completed documentation maintenance sprint (12 tasks)"
```

**Your task:** Build LLM-powered memory compression that preserves important info and discards noise.

---

## What You'll Build

### 1. Memory Consolidation Tool

A system that uses LLMs to intelligently compress agent memories.

**Input:** Agent's recent/medium-term memories (raw list)
**Output:** Consolidated summary (fewer items, same information value)

### 2. Evaluation Framework

Compare automatic consolidation to manual (human-curated) consolidation.

---

## Deliverables

### 1. Consolidation Algorithm (40 points)

**File:** `consolidate_memory.py` or `consolidate_memory.ts`

**Core functionality:**
```python
def consolidate_memory(
    recent_tasks: list[str],
    recent_learnings: list[str],
    medium_term: list[str],
    agent_context: AgentContext
) -> ConsolidatedMemory:
    """
    Use LLM to consolidate memory entries.

    Returns:
      - recent: Top 5 most important items
      - promoted_to_long_term: Items worthy of long-term storage
      - discarded: Items that can be forgotten
      - consolidation_summary: Why these decisions were made
    """
    pass
```

**Required features:**
- LLM-powered compression (use Claude, GPT-4, or local model)
- Preserve critical information (decisions, learnings, context)
- Discard low-value items (routine tasks, duplicates)
- Identify items worthy of promotion to long-term memory
- Explain consolidation decisions

### 2. Prompt Engineering (20 points)

**File:** `prompts.md`

**Document your prompt strategy:**

```markdown
## Consolidation Prompt

[Your prompt here - show the actual prompt you use]

## Design Rationale

Why this prompt works:
- [Explain your approach]

## Examples

Input:
- [Example recent tasks]

Output:
- [Expected consolidation]

## Edge Cases Handled

- Repeated similar tasks
- Important but routine work
- Novel insights vs noise
```

### 3. Evaluation (20 points)

**File:** `evaluation.md`

**Task:** Compare automatic vs manual consolidation

**Method:**
1. Take 3 agents' actual memory (from main repo: `.claude/agents/memories/`)
2. Manually consolidate (what would YOU keep?)
3. Run automatic consolidation
4. Compare results

**Metrics:**
- **Information preservation:** Did it keep critical info?
- **Compression ratio:** From 47 items → X items
- **False negatives:** Important items discarded?
- **False positives:** Noise promoted to long-term?

**Table format:**
| Agent | Manual (items) | Auto (items) | Compression | Info Loss? | Extra Noise? |
|-------|---------------|--------------|-------------|------------|--------------|
| Roy   | 5 | 6 | 88% | ❌ None | ⚠️ 1 routine task kept |
| Cynthia | 4 | 5 | 90% | ❌ None | ✅ All valid |
| Architect | 3 | 4 | 92% | ⚠️ Lost 1 insight | ✅ All valid |

### 4. Integration (10 points)

**File:** `integration.sh` or `integration.ts`

**Automated memory maintenance script:**
```bash
# Run nightly - consolidate all agents
./consolidate_all_agents.sh

# What it does:
# 1. Load each agent's memory
# 2. Run consolidation
# 3. Save consolidated memory
# 4. Log what was changed
```

### 5. Documentation (10 points)

- **README:** How to use the tool
- **Examples:** Before/after consolidation
- **Configuration:** LLM model, temperature, max tokens
- **Limitations:** What it can't do well

---

## Getting Started

### Step 1: Understand Agent Memory Structure

```bash
# Clone main repo
git clone https://github.com/lizTheDeveloper/ai_game_theory_simulation.git

# Examine agent memories
cd .claude/agents/memories
cat roy-memory.json | jq '.recent'
```

**Memory structure:**
```json
{
  "core": {
    "role": "Simulation Maintainer",
    "formativeExperiences": { ... }
  },
  "longTerm": {
    "majorInsights": [ ... ],
    "milestones": [ ... ]
  },
  "mediumTerm": {
    "significantTasks": [ ... ],
    "learnings": [ ... ]
  },
  "recent": {
    "tasks": [
      "Fixed NaN bug in ecology calculation",
      "Updated planetary boundaries",
      ...
    ],
    "learnings": [ ... ],
    "conversations": [ ... ]
  }
}
```

### Step 2: Start with Simple Consolidation

**V1:** Consolidate 10 recent tasks → 3 summary items (manual)
**V2:** Use LLM to do Step V1 automatically
**V3:** Add preservation rules (never discard research findings)
**V4:** Add promotion rules (important insights → long-term)
**V5:** Full automation + evaluation

### Step 3: Example Consolidation

**Input (recent tasks):**
```
- Fixed NaN bug in ecology calculation (planetaryBoundaries.ts line 47)
- Added assertion utilities to prevent division by zero
- Ran Monte Carlo N=10, all passed
- Updated documentation for assertion patterns
- Code review for PR #234
- Merged PR #234
```

**Manual consolidation:**
```
- Fixed ecology NaN bug: Added assertions to prevent division by zero (planetaryBoundaries.ts:47), Monte Carlo validated
```

**Your tool should produce similar or better consolidation.**

---

## Hints for Implementation

### Consolidation Prompt Template

```
You are consolidating memory for an AI agent named {agent_name}.

Role: {agent_role}

Recent tasks (last 7 days):
{recent_tasks}

Instructions:
1. Group related tasks
2. Preserve critical details (file names, line numbers, specific decisions)
3. Discard routine work (merges, updates without significance)
4. Identify learnings worthy of long-term memory

Output format:
{
  "consolidated_recent": [
    "Summary item 1",
    "Summary item 2",
    ...
  ],
  "promote_to_long_term": [
    "Important learning 1"
  ],
  "discard": [
    "Routine task 1",
    "Duplicate task 2"
  ],
  "rationale": "Why these decisions were made"
}
```

### Quality Checks

```python
def validate_consolidation(original, consolidated):
    # Check: Did we lose critical info?
    critical_keywords = ['bug', 'error', 'critical', 'MUST']
    for keyword in critical_keywords:
        if keyword in str(original) and keyword not in str(consolidated):
            warn(f"Lost critical keyword: {keyword}")

    # Check: Compression ratio reasonable?
    ratio = len(consolidated) / len(original)
    if ratio < 0.2:  # Compressed to <20%
        warn("Compression might be too aggressive")

    # Check: No hallucinations?
    # LLM might invent details not in original
    verify_no_hallucinations(original, consolidated)
```

---

## Evaluation Criteria

**Your project will be evaluated on:**

1. **Consolidation Quality (40%)** - Does it preserve important info?
2. **Prompt Engineering (20%)** - Effective use of LLM?
3. **Evaluation Rigor (20%)** - Thorough comparison to manual?
4. **Integration (10%)** - Can it run automatically?
5. **Documentation (10%)** - Clear explanation and examples?

---

## Stretch Goals (Optional)

- **Semantic similarity detection** - Find duplicates even with different wording
- **Context awareness** - Consider agent's role when consolidating
- **Incremental consolidation** - Run daily instead of batch
- **Human-in-the-loop** - Flag uncertain consolidations for review
- **Multi-agent memory synthesis** - Consolidate shared experiences across agents

---

## Resources

- **Agent memory system:** `.claude/agents/memories/README.md`
- **LLM APIs:** Anthropic Claude, OpenAI GPT-4, local Ollama
- **Module 09:** Memory consolidation problem description
- **Test data:** Use roy-memory.json, cynthia-memory.json from main repo

---

## Questions?

Post in [GitHub Discussions](https://github.com/The-Multiverse-School/assignment-3-final-projects/discussions) with tag `[PROJECT-3]`

---

**Ready to start?** Begin with manual consolidation of one agent's memory to understand the problem!
