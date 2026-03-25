# sec-hunt

Adversarial security vulnerability hunting skill for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). Scans your codebase against 25+ CWE-mapped security anti-patterns using a 3-agent adversarial pipeline.

## Origin

This skill was inspired by and built on top of [Arcanum-Sec/sec-context](https://github.com/Arcanum-Sec/sec-context) by Jason Haddix / Arcanum Information Security. That project provides a curated, LLM-consumable security reference distilled from 150+ sources (CVE databases, academic papers, security blogs, developer forums, GitHub advisories) documenting the dangerous anti-patterns AI coding assistants consistently reproduce. The sec-context repo proposed using this material in LLM system prompts, RAG pipelines, or dedicated security review agents — this skill is an implementation of that idea, packaging the reference material into a structured adversarial multi-agent pipeline for Claude Code.

## How it works

```
Scanner (breadth scan) --> Verifier (deep verification) --> Arbiter (final judgment)
```

| Agent | Role | Reference material |
|-------|------|--------------------|
| Scanner | Checks code against all 25+ patterns | Full BREADTH reference (~65K tokens) |
| Verifier | Stress-tests findings with attack scenarios and edge cases | Relevant DEPTH sections only (~15-30K tokens) |
| Arbiter | Independent code review, resolves disagreements | No reference material — just both reports |

The pipeline uses **smart context injection**: the orchestrator parses the Scanner's CWE findings and extracts only the matching deep-dive sections for the Verifier, keeping context lean and focused.

## Anti-patterns covered

25+ patterns across 6 categories, each with CWE mapping:

| Category | CWEs | Examples |
|----------|------|----------|
| Secrets & Credentials | CWE-798, CWE-259 | Hardcoded API keys, passwords in config |
| Injection | CWE-89, CWE-78, CWE-90, CWE-643 | SQL, command, LDAP, XPath, NoSQL, SSTI |
| Cross-Site Scripting | CWE-79, CWE-80 | Reflected, stored, DOM-based, mXSS |
| Auth & Sessions | CWE-287, CWE-384, CWE-307 | Weak auth, session fixation, JWT misuse |
| Cryptographic Failures | CWE-327, CWE-330, CWE-326 | Weak algorithms, insecure RNG, ECB mode |
| Input Validation | CWE-20, CWE-22, CWE-434 | Path traversal, file upload, ReDoS |
| + more | CWE-770, CWE-200, CWE-346... | Rate limiting, data exposure, CORS, headers |

## Installation

Copy the `sec-hunt` folder into your Claude Code skills directory:

```bash
# Clone the repo
git clone https://github.com/ronneylira/sec-hunt.git

# Copy to Claude Code skills
cp -r sec-hunt ~/.claude/skills/sec-hunt
```

### Download reference files

The reference material is sourced from [Arcanum-Sec/sec-context](https://github.com/Arcanum-Sec/sec-context) and must be downloaded into the `references/` directory:

```bash
cd ~/.claude/skills/sec-hunt

mkdir -p references

curl -sL "https://raw.githubusercontent.com/Arcanum-Sec/sec-context/main/ANTI_PATTERNS_BREADTH.md" \
  -o references/ANTI_PATTERNS_BREADTH.md

curl -sL "https://raw.githubusercontent.com/Arcanum-Sec/sec-context/main/ANTI_PATTERNS_DEPTH.md" \
  -o references/ANTI_PATTERNS_DEPTH.md
```

## Usage

```
/sec-hunt                              # Scan entire project
/sec-hunt src/                         # Scan specific directory
/sec-hunt lib/auth.ts                  # Scan specific file
/sec-hunt -b feature-xyz              # Scan files changed in branch vs main
/sec-hunt -b feature-xyz --base dev   # Scan files changed in branch vs dev
```

## Output

The final report includes:

- Risk rating (CRITICAL / HIGH / MODERATE / LOW / CLEAN)
- Confirmed vulnerabilities table with severity, CWE, file, line, description, and remediation
- Low-confidence items flagged for manual review
- Top remediation priorities
- Dismissed findings (collapsed, for transparency)

## Adversarial scoring

Each agent has an incentive structure that drives thoroughness:

- **Scanner**: Rewarded for finding real vulnerabilities (scored by severity). False positives cost nothing — missing a real vulnerability loses points.
- **Verifier**: Rewarded for disproving false positives, but penalized 3x for wrongly dismissing real vulnerabilities. Only disproves when confidence > 75%.
- **Arbiter**: Scored on correctness of final judgment. Reads code independently before deciding.

## Tech stack detection

The skill auto-detects your project's tech stack (`package.json`, `go.mod`, `requirements.txt`, etc.) and tells agents which language-specific patterns and framework protections to focus on.

## Companion skill

[sec-review](https://github.com/ronneylira/sec-review) — Change-focused security review for PRs and branches. Uses the same reference material and adversarial pattern but produces a merge/block recommendation instead of a full audit.

## Security reference

The anti-pattern reference material is from [Arcanum-Sec/sec-context](https://github.com/Arcanum-Sec/sec-context), a curated LLM-consumable security reference distilled from 150+ sources including CVE databases, academic papers, security blogs, and GitHub advisories. Licensed under CC BY 4.0 by Jason Haddix / Arcanum Information Security.

## License

MIT
