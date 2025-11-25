# Vibe Coding Guide for ComfyUI Frontend

A comprehensive guide for AI-assisted development that prevents hallucinations and ensures code quality.

## What is Vibe Coding?

Vibe coding is an AI-assisted software development approach where you describe what you want and let AI generate the code. However, **raw AI outputs hallucinate ~20% of logic** (JetBrains 2025 survey), so structure and guardrails are essential.

## The Problem: AI Code Risks

According to a 2025 Veracode study:
- **45% of AI-generated code introduces security vulnerabilities**
- Commercial models hallucinate non-existent packages **5.2%** of the time
- Open-source models hallucinate packages **21.7%** of the time
- Attackers exploit this via "slopsquatting" (fake packages with hallucinated names)

## Core Principles

### 1. Plan Before Prompting
Never start coding without a plan. Create:
- Product Requirements Document (PRD)
- Wireframes or workflow diagrams
- Data structure definitions

### 2. Prompt with Constraints
Always specify constraints to reduce chaos:
```
"Vue 3 Composition API, TypeScript strict mode, no any types,
follow existing patterns in src/components"
```

OWASP reports **40% fewer issues** with constrained prompting.

### 3. Verify, Don't Trust
- AI wants to make you happy, not be correct
- Read through changes before accepting
- Run tests after every change
- Check for obvious hallucinations

### 4. Treat AI as Collaborator, Not Magic
- AI is your intern, not your replacement
- Manage it ruthlessly
- Chunk and clarify requirements
- Push back on bad plans

## Recommended Workflow

### Explore-Plan-Code-Commit Flow

```
1. EXPLORE: Ask AI to read files WITHOUT writing code
   "Read src/components/graph/ and explain the architecture"

2. PLAN: Request a detailed plan, trigger extended thinking
   "Think step by step and create a plan for adding feature X"

3. CODE: Implement only after confirming approach
   "Implement step 1 of the plan"

4. VERIFY: Run tests, typecheck, lint
   pnpm typecheck && pnpm lint && pnpm test:unit

5. COMMIT: Use context-aware commit messages
```

### Test-Driven Development (Recommended)
1. Write test first
2. Verify test fails
3. Ask AI to implement until test passes
4. Refactor if needed

## Project Structure for AI

```
project/
├── CLAUDE.md                    # Project-level AI context
├── .claude/
│   ├── settings.json            # Permissions & config
│   └── commands/                # Custom slash commands
│       ├── review.md
│       ├── test.md
│       └── feature.md
├── src/
│   └── components/
│       └── CLAUDE.md            # Component-specific context
└── docs/
    └── CLAUDE.md                # Docs-specific context
```

## Session Management

### Clear Context Regularly
Use `/clear` between major tasks to:
- Reset context window
- Improve focus
- Prevent context pollution

### Checkpoint Often
- Commit working code frequently
- Use descriptive commit messages
- Create restore points before risky changes

## Error Prevention Checklist

Before accepting AI changes:
- [ ] Read the diff carefully
- [ ] Check for hallucinated imports/packages
- [ ] Verify no `any` types were introduced
- [ ] Run `pnpm typecheck`
- [ ] Run `pnpm lint`
- [ ] Run relevant tests
- [ ] Check for security vulnerabilities (OWASP Top 10)

## When Things Go Wrong

### Course Correction
- **Escape**: Interrupt current operation
- **Double Escape**: Backtrack and explore alternatives
- **`/clear`**: Reset context and start fresh

### Common Hallucination Patterns
1. Non-existent npm packages
2. Made-up API methods
3. Incorrect TypeScript types
4. Fabricated file paths
5. Wrong function signatures

## Tools & Integrations

### Essential MCP Servers
- **GitHub MCP**: Issue tracking, PR management
- **Sequential Thinking**: Structured problem-solving
- **Playwright MCP**: Web automation and testing

### Quality Assurance
- Unit tests with Vitest
- E2E tests with Playwright
- TypeScript strict mode
- ESLint + Prettier

## Resources

- [Claude Code Best Practices (Anthropic)](https://www.anthropic.com/engineering/claude-code-best-practices)
- [Agent Rules Repository](https://github.com/steipete/agent-rules)
- [Vibe Coding Best Practices (Softr)](https://www.softr.io/blog/vibe-coding-best-practices)
- [Vibe Coding Risks (Zencoder)](https://zencoder.ai/blog/vibe-coding-risks)

## Quick Commands

```bash
# Start development
pnpm dev

# Quality checks
pnpm typecheck && pnpm lint && pnpm test:unit

# Single test file
pnpm test:unit -- path/to/test.test.ts

# Format code
pnpm format
```

---

## ComfyUI Frontend Compliance Baseline

Audit performed: November 2025

### Current State

| Rule | Compliance | Violations | New Code Policy |
|------|------------|------------|-----------------|
| No `any` types | 92.5% | 309 existing | **Strict** - no new violations |
| Use `cn()` for classes | 93.4% | 27 files | **Required** for new code |
| No `dark:` variants | 99.8% | 1 file | **Required** |
| Composition API | 96.1% | 16 files | **Required** |
| XSS protection | Good | DOMPurify used | **Required** |
| No hardcoded secrets | Moderate | Firebase keys (public) | Environment vars |

### Policy: New Code Only

All rules are **strictly enforced for new code**. Existing violations are documented in [COMPLIANCE_REPORT.md](./COMPLIANCE_REPORT.md) and grandfathered.

**What this means:**
- Don't add new `any` types (existing 309 are tolerated)
- Don't add new `:class="[]"` patterns (use `cn()`)
- Don't add new `dark:` Tailwind variants
- All new components must use Composition API

### Verification Commands

```bash
# Check for any type violations (should not increase)
grep -r ": any\|as any" src/ --include="*.ts" --include="*.vue" | wc -l

# Check for class array violations
grep -r ':class="\[' src/ --include="*.vue" | wc -l

# Run full quality check
pnpm typecheck && pnpm lint && pnpm test:unit
```

### See Also

- [COMPLIANCE_REPORT.md](./COMPLIANCE_REPORT.md) - Full audit details
- [RULES_AND_GUARDRAILS.md](./RULES_AND_GUARDRAILS.md) - Detailed rules
