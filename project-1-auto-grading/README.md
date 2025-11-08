# Project 1: Automatic Grading System

**Difficulty:** Medium | **Time:** 10-15 hours | **Points:** 100

---

## Problem Statement

Manual research verification takes Cynthia and Sylvia 1-2 hours per file. This doesn't scale. Build an automated grading system that:
1. Parses research markdown files
2. Extracts claims
3. Verifies claims against PDF database via MCP
4. Classifies errors by severity
5. Generates grade (0-100)

---

## What You'll Build

**Python script:** `grade_research.py`

**Input:** Research markdown file
**Output:** Grade + detailed breakdown

**Example:**
```bash
python grade_research.py research/nuclear_winter_20251015.md
```

**Output:**
```
Grade: 85/100

Breakdown:
- 12 claims verified ✓
- 2 unsupported claims (minor) -10pts
- 1 fabricated parameter (moderate) -5pts

Details:
[Claim 1] "Robock 2007 shows -25°C drop" → VERIFIED
[Claim 2] "Toon 2019 duration 5 years" → UNSUPPORTED (paper says 2-5 years)
[Claim 3] "50% mortality threshold" → FABRICATED (no source found)
```

---

## Deliverables

### 1. Implementation (40 points)

**File:** `grade_research.py`

**Required functions:**
```python
def extract_claims(filepath: str) -> list[Claim]:
    """Parse markdown, return list of research claims"""
    pass

def verify_claim(claim: Claim, mcp_server) -> VerificationResult:
    """Use MCP semantic search to verify claim"""
    pass

def classify_error(claim, verification) -> Severity:
    """Classify as: verified, unsupported, fabricated, contradicted"""
    pass

def calculate_grade(results: list[VerificationResult]) -> int:
    """Apply severity-weighted grading"""
    pass
```

### 2. Testing (20 points)

**File:** `test_grader.py`

**Test cases:**
- Known-good file (should score 95-100)
- Known-bad file with fabrication (should score <70)
- Edge cases (empty file, malformed markdown)

### 3. Evaluation (20 points)

**File:** `evaluation.md`

**Compare automatic grades to manual Cynthia/Sylvia grades:**
- Test on 5 research files
- Show: Manual grade vs Auto grade
- Calculate: Mean absolute error
- Discuss: Where does it fail? Why?

### 4. Documentation (10 points)

**File:** `README.md` (this file - add to it!)

**Add:**
- Installation instructions
- Usage examples
- Limitations
- Future improvements

### 5. Code Quality (10 points)

- Type hints
- Docstrings
- Error handling
- Clean, readable code

---

## Getting Started

### 1. Set up MCP server

You'll need the PDF RAG MCP server from the main project:
```bash
# Clone main repo
git clone https://github.com/lizTheDeveloper/ai_game_theory_simulation.git

# Install PDF RAG server
cd mcp-servers/pdf-rag
pip install -r requirements.txt
```

### 2. Install dependencies

```bash
pip install anthropic  # or openai, or use local LLM
pip install markdown
pip install pytest
```

### 3. Start with simple version

```python
# v1: Just count claims (no verification)
# v2: Add MCP verification
# v3: Add severity classification
# v4: Add grading algorithm
```

---

## Grading Algorithm Hints

**Suggested penalties:**
- **Unsupported claim:** -5 pts each
- **Fabricated parameter:** -10 pts each
- **Contradicted by research:** -15 pts each
- **Missing source:** -3 pts each

**Base score:** 100 - penalties = final grade

---

## Evaluation Criteria

**Your automatic grader will be evaluated on:**
1. **Accuracy:** How close to manual grades? (Target: <10% error)
2. **Coverage:** Does it catch all claim types?
3. **Explainability:** Can you tell WHY it gave that grade?
4. **Robustness:** Does it handle edge cases?

---

## Example Research Files to Test

Use these from the main repo:
- `research/nuclear_winter_validation_20251024.md` (should score high)
- `research/mitigation_technologies_20251015.md` (has some gaps)
- Create your own test files with known errors

---

## Stretch Goals (Optional)

- Web UI for grading
- Batch processing (grade entire /research/ directory)
- Integration with CI/CD (block PR if grade < B)
- Fine-tuned severity weights based on error type

---

## Questions?

Post in [GitHub Discussions](https://github.com/The-Multiverse-School/assignment-3-final-projects/discussions) with tag `[PROJECT-1]`

---

**Ready to start?** Create `grade_research.py` and start coding!
