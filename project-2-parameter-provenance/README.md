# Project 2: Parameter Provenance Taxonomy

**Difficulty:** Medium | **Time:** 10-15 hours | **Points:** 100

---

## Problem Statement

The Super Alignment to Utopia simulation has ~150 parameters scattered across 40+ modules:
- Climate tipping thresholds
- AI capability growth rates
- Economic multipliers
- Mortality rates
- Social cohesion factors

**Problem:** We don't know which parameters have research backing and which are "best guesses."

**Your task:** Build a taxonomy and audit tool to classify parameter provenance.

---

## What You'll Build

### 1. Parameter Classification Taxonomy

A system to categorize parameters by evidence quality:

```
Level 1: PEER-REVIEWED (highest confidence)
  - Direct citation to published research
  - Example: "Nuclear winter -25°C (Robock 2007)"

Level 2: EXPERT CONSENSUS
  - Multiple sources agree
  - Example: "2°C warming threshold (IPCC reports)"

Level 3: EMPIRICAL DATA
  - Based on historical data
  - Example: "GDP growth 2-3% (World Bank 1990-2020)"

Level 4: REASONABLE ESTIMATE
  - Educated guess with justification
  - Example: "AI training cost halving every 18 months (Moore's Law analogy)"

Level 5: PLACEHOLDER
  - Arbitrary value, needs research
  - Example: "Social cohesion decay rate: 0.05/month"
```

### 2. Audit Tool

A script that scans simulation code and generates a provenance report.

---

## Deliverables

### 1. Classification System (20 points)

**File:** `taxonomy.md`

**Contents:**
- Full taxonomy (5 levels as above)
- Classification criteria for each level
- Edge cases (what if sources contradict?)
- Examples from the simulation

### 2. Audit Script (40 points)

**File:** `audit_parameters.ts` or `audit_parameters.py`

**Functionality:**
```bash
# Scan all simulation files
npm run audit

# Output:
# Parameter Provenance Report
# ===========================
#
# CRITICAL PARAMETERS (affect >3 systems):
# - nuclearWinterTempDrop: Level 1 (Robock 2007) ✓
# - aiCapabilityGrowthRate: Level 5 (placeholder) ❌
# - climateCollapseTHreshold: Level 2 (IPCC consensus) ✓
#
# MEDIUM PARAMETERS:
# - ...
#
# SUMMARY:
# - Level 1: 23 params (15%)
# - Level 2: 45 params (30%)
# - Level 3: 32 params (21%)
# - Level 4: 38 params (25%)
# - Level 5: 12 params (8%) ⚠️ NEEDS RESEARCH
```

**Required features:**
- Scan TypeScript/JavaScript files for numeric constants
- Parse comments for citations
- Classify parameters automatically where possible
- Flag parameters needing research
- Generate markdown report

### 3. Manual Audit (20 points)

**File:** `audit_results.md`

**Task:** Manually audit 20 parameters from the simulation:
- Choose 10 CRITICAL parameters (affect multiple systems)
- Choose 10 MEDIUM parameters

**For each, document:**
- Parameter name
- Current value
- Source/justification (if any)
- Your classification (Level 1-5)
- Recommended action (keep/research/update)

### 4. Recommendations (10 points)

**File:** `recommendations.md`

**Contents:**
- Which Level 5 parameters should be researched first? (Priority list)
- Suggested research sources for top 5 parameters
- Process for maintaining provenance going forward

### 5. Documentation & Code Quality (10 points)

- **README:** How to run the audit tool
- **Tests:** Test cases for classification logic
- **Clean code:** TypeScript types, error handling
- **Examples:** Sample output from audit

---

## Getting Started

### Step 1: Understand the Simulation Structure

```bash
# Clone main repo
git clone https://github.com/lizTheDeveloper/ai_game_theory_simulation.git

# Explore parameter locations
cd ai_game_theory_simulation/src/simulation
grep -r "const.*=.*[0-9]" . | head -20
```

### Step 2: Start Small

**V1:** Manually classify 5 parameters
**V2:** Write script to extract parameters from one file
**V3:** Add citation parsing from comments
**V4:** Expand to all files
**V5:** Generate report

### Step 3: Example Parameter

```typescript
// From nuclearWinter.ts

/**
 * Temperature drop from nuclear winter
 * Source: Robock 2007 "Nuclear winter revisited"
 * Range: -15°C to -25°C (depends on warhead count)
 */
const TEMP_DROP_PER_WARHEAD = -0.8; // °C per 100kt yield

// Your tool should detect:
// - Parameter: TEMP_DROP_PER_WARHEAD
// - Value: -0.8
// - Unit: °C per 100kt
// - Source: Robock 2007
// - Classification: Level 1 (peer-reviewed)
```

---

## Hints for Implementation

### Parsing Strategy

**Option A: Regex-based (simpler)**
```typescript
// Find const declarations with numbers
const paramRegex = /const\s+([A-Z_]+)\s*=\s*([-\d.]+)/g;

// Find citations in comments above
const citationRegex = /\/\*\*[\s\S]*?Source:\s*([^\n]+)/;
```

**Option B: AST-based (more robust)**
```typescript
import * as ts from 'typescript';

// Parse TypeScript AST
// Find variable declarations
// Check for numeric initializers
// Look for JSDoc comments
```

### Classification Logic

```typescript
function classifyParameter(param: Parameter): Level {
  if (param.citation && isPeerReviewed(param.citation)) {
    return 'LEVEL_1_PEER_REVIEWED';
  }

  if (param.citations && param.citations.length > 2) {
    return 'LEVEL_2_CONSENSUS';
  }

  if (param.comment.includes('historical data')) {
    return 'LEVEL_3_EMPIRICAL';
  }

  if (param.comment.includes('estimate') || param.comment.includes('assumption')) {
    return 'LEVEL_4_ESTIMATE';
  }

  if (!param.citation) {
    return 'LEVEL_5_PLACEHOLDER';
  }
}
```

---

## Evaluation Criteria

**Your project will be evaluated on:**

1. **Taxonomy Quality (20%)** - Is the classification system clear and useful?
2. **Audit Tool Accuracy (40%)** - Does it correctly identify parameters and sources?
3. **Manual Audit Depth (20%)** - Thorough analysis of 20 parameters?
4. **Recommendations (10%)** - Actionable prioritization?
5. **Documentation (10%)** - Can someone else use your tool?

---

## Stretch Goals (Optional)

- **Integration with Zotero MCP** - Auto-verify citations exist
- **Confidence scores** - Not just levels, but 0-100 confidence
- **Interactive report** - HTML output with filtering
- **GitHub Action** - Auto-audit on every commit
- **Citation graph** - Visualize which papers back which parameters

---

## Resources

- **Main simulation repo:** https://github.com/lizTheDeveloper/ai_game_theory_simulation
- **Research directory:** `/research/` in main repo
- **Module 09:** Crisis case study on research fabrication
- **TypeScript AST docs:** https://astexplorer.net/

---

## Questions?

Post in [GitHub Discussions](https://github.com/The-Multiverse-School/assignment-3-final-projects/discussions) with tag `[PROJECT-2]`

---

**Ready to start?** Begin with `taxonomy.md` - define your classification system first!
