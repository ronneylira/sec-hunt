---
name: sec-hunt
description: "Run adversarial security vulnerability hunting on your codebase using 25+ anti-pattern references (CWE-mapped). Uses 3 isolated agents (Scanner, Verifier, Arbiter) with deep security knowledge. Invoke with /sec-hunt, /sec-hunt [path], or /sec-hunt -b <branch> [--base <base>]."
argument-hint: "[path | -b <branch> [--base <base-branch>]]"
disable-model-invocation: true
---

# Sec Hunt — Adversarial Security Vulnerability Hunting

Run a 3-agent adversarial security scan on your codebase, powered by 25+ CWE-mapped anti-pattern references distilled from 150+ security sources.

## Usage

```
/sec-hunt                # Scan entire project
/sec-hunt src/           # Scan specific directory
/sec-hunt lib/auth.ts    # Scan specific file
/sec-hunt -b feature-xyz              # Scan files changed in feature-xyz vs main
/sec-hunt -b feature-xyz --base dev   # Scan files changed in feature-xyz vs dev
```

## Target

The raw arguments are: $ARGUMENTS

**Parse the arguments as follows:**

1. If arguments contain `-b <branch>`: this is a **branch diff mode**.
   - Extract the branch name after `-b`.
   - If `--base <base-branch>` is also present, use that as the base branch. Otherwise default to `main`.
   - Run `git diff --name-only <base>...<branch>` using the Bash tool to get the list of changed files.
   - If the command fails (e.g. branch not found), report the error to the user and stop.
   - If no files changed, tell the user there are no changes to scan and stop.
   - The scan target is the list of changed files (scan their full contents, not just the diff).
2. If arguments do NOT contain `-b`: treat the entire argument string as a **path target** (file or directory). If empty, scan the current working directory.

## Execution Steps

You MUST follow these steps in exact order. Each agent runs as a separate subagent via the Agent tool to ensure context isolation.

### Step 0: Detect tech stack

Before launching any agent, detect the project's tech stack by checking for the presence of these files (use Glob):
- `package.json` → Node.js/TypeScript (read it to check for React, Vue, Angular, Next.js, Express, Hono, etc.)
- `requirements.txt` / `pyproject.toml` / `setup.py` → Python
- `go.mod` → Go
- `Cargo.toml` → Rust
- `*.csproj` / `*.sln` → .NET/C#
- `pom.xml` / `build.gradle` → Java
- `Gemfile` → Ruby
- `composer.json` → PHP

Store the detected stack as a short string (e.g. "Node.js + TypeScript + React + Hono" or "Python + Django"). This will be passed to agents for context.

### Step 1: Parse arguments and resolve target

Follow the rules in the **Target** section above to determine the scan target. If in branch diff mode, run the git diff command now and collect the file list.

### Step 2: Read the prompt files and reference material

Read these files:
- `${CLAUDE_SKILL_DIR}/prompts/scanner.md`
- `${CLAUDE_SKILL_DIR}/prompts/verifier.md`
- `${CLAUDE_SKILL_DIR}/prompts/arbiter.md`
- `${CLAUDE_SKILL_DIR}/references/ANTI_PATTERNS_BREADTH.md`

Do NOT read ANTI_PATTERNS_DEPTH.md yet — it will be read selectively in Step 4.

### Step 3: Run the Scanner Agent

Launch a general-purpose subagent with the scanner prompt. Include in the agent's task:
- The scan target (file list or path)
- The detected tech stack
- The FULL content of `ANTI_PATTERNS_BREADTH.md` as reference material

Use `model: "sonnet"` for this agent.

**Important:** Prepend the scanner prompt, then add a section:

```
## Your Reference Material (ANTI_PATTERNS_BREADTH)

[full content of ANTI_PATTERNS_BREADTH.md here]

## Tech Stack

[detected tech stack]

## Scan Target

[file list or path]
```

Wait for the Scanner to complete and capture its full output.

### Step 3b: Check for findings

If the Scanner reported TOTAL FINDINGS: 0, skip Steps 4-5 and go directly to Step 6 with a clean report. No need to run Verifier and Arbiter on zero findings.

### Step 4: Extract relevant DEPTH sections and run the Verifier Agent

This is the smart context injection step:

1. Parse the Scanner's output to extract the **CWE SUMMARY** line (the list of unique CWE IDs found).
2. Read `${CLAUDE_SKILL_DIR}/references/ANTI_PATTERNS_DEPTH.md`.
3. Map the found CWEs to the 6 deep-dive sections in the DEPTH file. Each section is a top-level H1 heading (`# Pattern N: ...`). Extract from one H1 to the next H1:
   - CWE-798, CWE-259, CWE-321 → `# Pattern 1: Hardcoded Secrets and Credential Management` (line 129–848)
   - CWE-89, CWE-77, CWE-78 → `# Pattern 2: SQL Injection and Command Injection` (line 849–1659)
   - CWE-79, CWE-80, CWE-83, CWE-87 → `# Pattern 3: Cross-Site Scripting (XSS)` (line 1660–2823)
   - CWE-287, CWE-384, CWE-613, CWE-307, CWE-308, CWE-640, CWE-1275 → `# Pattern 4: Authentication and Session Security` (line 2824–4461)
   - CWE-327, CWE-328, CWE-330, CWE-326, CWE-759 → `# Pattern 5: Cryptographic Failures` (line 4462–5800)
   - CWE-20, CWE-1284, CWE-1333, CWE-22, CWE-180 → `# Pattern 6: Input Validation and Data Sanitization` (line 5801–7194)
   - Note: CWE-1357 (Slopsquatting) has no deep-dive section — the BREADTH coverage is sufficient.
4. Use the Read tool with `offset` and `limit` parameters to extract ONLY the matching sections. If no CWE maps to a DEPTH section, include the Executive Summary (line 7195–7297) and Testing Recommendations (line 7298–7522) instead.
5. Launch a NEW general-purpose subagent with the verifier prompt. Inject:
   - The Scanner's structured finding list (SEC-IDs, files, lines, CWEs, claims, evidence, severity, points)
   - The extracted DEPTH sections as reference material
   - Do NOT include the Scanner's narrative or methodology text

Use `model: "sonnet"` for this agent.

**Important:** Prepend the verifier prompt, then add:

```
## Deep-Dive Reference Material (relevant sections only)

[extracted DEPTH sections here]

## Scanner Findings to Verify

[Scanner's structured findings here]
```

Wait for the Verifier to complete and capture its full output.

### Step 5: Run the Arbiter Agent

Launch a NEW general-purpose subagent with the arbiter prompt. Inject BOTH:
- The Scanner's full report
- The Verifier's full challenge report

Use `model: "sonnet"` for this agent.

Do NOT inject any reference material — the Arbiter works from the two reports and its own code reading.

Wait for the Arbiter to complete and capture its full output.

### Step 6: Present the Final Report

Display the Arbiter's final security audit report to the user. Include:

1. **Header with context**: tech stack detected, files scanned count, scan mode used
2. The summary stats (total found, confirmed, dismissed)
3. The risk rating
4. The confirmed vulnerabilities table (sorted by severity)
5. Low-confidence items flagged for manual review
6. Top remediation priorities
7. A collapsed/details section with dismissed findings (for transparency)

If zero vulnerabilities were confirmed, say so clearly — a clean report is a good result.

Format the final output as:

```
## Security Scan Results

**Tech stack:** [detected stack]
**Files scanned:** [count]
**Scan mode:** [full / path / branch diff]

[Arbiter's full report here]

<details>
<summary>Dismissed findings ([count])</summary>

[List of findings that were dismissed as false positives, with brief reasons]

</details>
```
