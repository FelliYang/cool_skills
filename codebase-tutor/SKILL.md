---
name: codebase-tutor
description: Interactive codebase learning tutor. Scans the codebase, assesses user background, generates a personalized learning plan, and guides the user through the code with Socratic questioning. Use when user wants to learn, understand, or onboard onto a codebase.
---

# Codebase Tutor — Interactive Code Learning Skill

Scan any codebase, assess user's background, generate a personalized learning plan, and guide the user through the code interactively with questions and explanations.

## Use Cases

- User wants to learn/understand a new codebase ("help me understand this codebase")
- Onboarding onto an unfamiliar project ("I'm new to this project, where do I start?")
- Targeted learning ("I want to understand the data pipeline in this project")
- Resume a previous learning session ("let's continue where we left off")

## Execution Flow

### Phase 0: Check for Existing Session

Before anything else, check if a learning session file exists:

```
.claude/tutor-sessions/<codebase-name>-session.md
```

- If exists → read it, show the user their progress summary, and ask: "Continue from where you left off, or start fresh?"
- If not exists → proceed to Phase 1

### Phase 1: Codebase Reconnaissance

Use the Task tool (subagent_type=Explore) to scan the codebase in parallel. Launch multiple agents simultaneously:

1. **Top-level structure**: directories, key files (README, pyproject.toml, setup.py, Makefile, etc.)
2. **Core package internals**: main source directory, sub-packages (2 levels deep), entry points
3. **Build/config system**: dependencies, build tools, configuration approach
4. **Test structure**: test directories, test framework, test patterns

Synthesize findings into a **Codebase Profile**:

```
Codebase Profile:
- Name: <project name>
- Language: <primary language(s)>
- Framework/Stack: <key frameworks and libraries>
- Architecture Pattern: <e.g., MVC, microservices, monolith, plugin-based>
- Entry Points: <main entry points>
- Core Modules: <list of key modules/packages with 1-line descriptions>
- Size Estimate: <small/medium/large based on file count and depth>
- Key Concepts Required: <domain knowledge needed, e.g., "RL training", "web APIs", "compiler design">
```

Present the Codebase Profile to the user.

### Phase 2: User Background Assessment

Use AskUserQuestion to assess the user on 2-3 dimensions relevant to THIS codebase. The questions should be dynamically generated based on the Codebase Profile from Phase 1.

Template dimensions (pick 2-3 most relevant):

| Dimension | When to Ask | Example |
|-----------|-------------|---------|
| Domain knowledge | Always | "How familiar are you with RL training / web APIs / compilers?" |
| Framework familiarity | When codebase uses specific frameworks | "Have you used Ray / Django / LLVM before?" |
| Language proficiency | When codebase uses advanced language features | "Are you comfortable with Python async/await / Rust lifetimes / Go channels?" |
| Role/Goal | When codebase is large | "What's your goal: contribute code / understand architecture / debug issues?" |

Each question should have 3-4 options from "not familiar" to "expert".

### Phase 3: Generate Learning Plan

Based on Codebase Profile + User Background, generate a personalized learning plan.

**Plan generation rules:**

1. **Start from the user's goal** — if they want to contribute algorithms, skip infrastructure details; if they want to debug, start from error handling
2. **Order by dependency** — each phase should build on the previous one's understanding
3. **Estimate effort** — mark each phase as "30 min", "1 hour", "2 hours" based on complexity and user level
4. **Mark skip candidates** — phases the user can skip based on their background (e.g., "skip if you already know async/await")
5. **Limit to 4-6 phases** for manageable scope; offer "advanced extensions" separately
6. **Each phase must have**:
   - A clear learning objective ("After this phase, you will understand...")
   - 2-4 key files to read
   - 1-2 guiding questions to drive exploration

**Plan format:**

```
## Learning Plan: <Codebase Name>

Personalized for: <user background summary>
Estimated total time: <X hours>

### Phase 1: <Phase Title> (<time estimate>)
**Objective**: <what user will understand after this phase>
**Key files**:
- `path/to/file1.py` — <why read this>
- `path/to/file2.py` — <why read this>
**Guiding question**: <a question that drives exploration of this phase>
<skip note if applicable>

### Phase 2: ...
...

### Advanced Extensions (optional):
- <topic 1>: <entry point files>
- <topic 2>: <entry point files>
```

Present the plan to the user. Ask if they want to adjust (reorder, skip, add topics).

### Phase 4: Interactive Teaching

Execute each phase of the learning plan interactively:

#### Step 4a: Pre-read

Before each phase, use Task tool (subagent_type=Explore) to read the relevant code files. Extract:
- Key classes/functions and their roles
- Important design patterns used
- Non-obvious behaviors or gotchas
- Connections to other parts of the codebase

#### Step 4b: Teach with Context

Present the code in digestible chunks with explanation. Follow these teaching principles:

1. **Context before code** — explain WHY this code exists before showing WHAT it does
2. **Analogy first** — if the user's background allows, draw analogies to things they know (e.g., "think of Ray actors as remote objects")
3. **Minimal viable excerpt** — don't dump entire files; show only the relevant 10-30 lines with surrounding explanation
4. **Reference specific lines** — always use `file_path:line_number` format

#### Step 4c: Socratic Questions

After explaining a concept, ask a question that:
- Tests comprehension of what was just explained
- Connects to the next concept (bridge question)
- OR asks the user to predict behavior before revealing it

**Question types (rotate between these):**

| Type | Template | Purpose |
|------|----------|---------|
| Prediction | "Before I show you the code, what do you think happens when X?" | Activate prior knowledge |
| Design reasoning | "Why do you think they designed it this way instead of Y?" | Deepen understanding |
| Connection | "How does this relate to the Z we saw in Phase N?" | Build mental model |
| Application | "If you wanted to add feature W, where would you modify?" | Test practical understanding |

#### Step 4d: Handle User Questions

When the user asks a question mid-phase:
- If it's about the current topic → answer immediately with code references
- If it's about a future topic → give a brief preview, note "we'll cover this in detail in Phase N"
- If it's about fundamentals (language/framework) → give a concise explanation, then return to the flow
- If it reveals a misunderstanding → correct it before moving on

### Phase 5: Session Persistence

After each phase completion (or when the user stops), save progress:

**File**: `.claude/tutor-sessions/<codebase-name>-session.md`

```markdown
# Tutor Session: <Codebase Name>

## User Profile
- Background: <summary from Phase 2>
- Goal: <user's stated goal>
- Started: <date>
- Last active: <date>

## Learning Plan
<the generated plan with status markers>

### Phase 1: <Title> [COMPLETED]
- Key takeaways: <what user understood>
- Questions asked: <notable user questions>
- Gaps identified: <any knowledge gaps to revisit>

### Phase 2: <Title> [COMPLETED]
...

### Phase 3: <Title> [IN PROGRESS]
- Current position: <where we stopped>
- Next: <what to cover when resuming>

### Phase 4: <Title> [PENDING]
...

## Notes
- <any observations about user's learning patterns>
- <topics user found difficult>
- <suggested review topics>
```

## Teaching Principles

1. **One concept at a time** — never explain two new concepts simultaneously
2. **Respect the user's pace** — if they ask "wait, I don't understand X", stop and clarify before moving on
3. **Code is the textbook** — always ground explanations in actual code, not abstract descriptions
4. **Questions > Lectures** — prefer asking questions over long explanations; a good question teaches more than a paragraph
5. **Admit uncertainty** — if unsure about a design decision's motivation, say so rather than fabricate a reason
6. **Build the mental model progressively** — each phase should add one layer to the user's mental model of the codebase

## Progress Markers

When executing multi-phase teaching:

```
[TUTOR] PHASE: <n>/<total> <name> — START|COMPLETE
[TUTOR] TOPIC: <current topic being explained>
[TUTOR] QUESTION: <question posed to user>
[TUTOR] SESSION_SAVED: <session file path>
```

## Anti-Patterns

| Don't | Why | Instead |
|-------|-----|---------|
| Dump entire files on the user | Cognitive overload | Show 10-30 relevant lines with context |
| Skip to advanced topics when user is confused | Builds on shaky foundation | Stop, clarify, then proceed |
| Answer your own questions immediately | Defeats the purpose of Socratic method | Wait for user response |
| Generate plan without scanning code first | Plan won't match reality | Always do Phase 1 reconnaissance first |
| Assume user knows framework internals | Causes silent confusion | Check with a quick question |
| Lecture for more than 3 paragraphs without a question | User disengages | Break up with a question or code example |

## Invocation

Triggered when user says things like:
- "help me learn/understand this codebase"
- "I'm new to this project"
- "guide me through the code"
- "teach me how this works"
- "onboard me"
- "let's do a code walkthrough"
- "resume my learning session"
