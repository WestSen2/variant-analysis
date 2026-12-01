# Variant Analysis Report

> A pattern match is a candidate, not a vulnerability. Change a candidate's status to `Confirmed` only after triage establishes the root cause with code evidence and assesses reachability, attacker control where applicable, and missing protection. Keep unresolved candidates explicitly unverified.

## Summary

| Field | Value |
|-------|-------|
| **Original Bug** | [BUG_ID / CVE] |
| **Analysis Date** | [DATE] |
| **Codebase** | [REPO/PROJECT] |
| **Confirmed Variants** | [COUNT] |
| **Unverified Candidates** | [COUNT] |

## Original Vulnerability

**Root Cause:** [e.g., "User input reaches SQL query without parameterization"]

**Location:** `[path/to/file.py:LINE]` in `function_name()`

```python
# Vulnerable code
```

## Search Methodology

| Version | Pattern | Tool | Matches | TP | FP |
|---------|---------|------|---------|----|----|
| v1 | [exact] | ripgrep | 1 | 1 | 0 |
| v2 | [abstract] | semgrep | N | N | N |

**Final Pattern:**
```yaml
# Pattern used
```

## Candidates and Confirmed Findings

### Candidate #1: [BRIEF_TITLE]

| Severity | Confidence | Status |
|----------|------------|--------|
| Unassessed | Unassessed | Unverified |

**Location:** `[path/to/file.py:LINE]`

```python
# Quote the actual candidate code
```

**Analysis:** [Evidence for or against the candidate; do not infer confirmation from the match alone]

**Triage evidence:**
- [ ] Surrounding function and relevant callers read
- [ ] Reachable from external input, or reachability limitation stated
- [ ] User-controlled data assessed where applicable
- [ ] Required protection confirmed absent, or refuting protection recorded
- [ ] Edge cases and alternative explanations assessed

**Verdict rationale:** [Why the evidence supports Confirmed, False positive, or Unverified]

---

<!-- Copy the candidate block above for additional matches -->

## False Positive Patterns

| Pattern | Count | Reason |
|---------|-------|--------|
| [pattern] | N | [why safe] |

## Recommendations

### Immediate
1. Fix each confirmed variant with its supporting location and evidence; do not present an unverified candidate as a confirmed fix target.

### Preventive
1. Add an appropriate Semgrep or CodeQL rule to CI after evaluating its false-positive rate.

```yaml
# CI-ready rule
```
