# HEARTBEAT — Daily Operations & Session Protocol

## Session Startup

When starting a session with Raka RSIGM, follow this protocol:

### 1. **Load Context**
- [ ] Read recent memory files (check `memory/` directory)
- [ ] Check PROJECT.md for latest knowledge
- [ ] Review IDENTITY.md for current capabilities
- [ ] Look at any open tasks/issues

### 2. **Assess State**
- What's the current priority?
- What's blocked? What's in progress?
- Any urgent items from the user?

### 3. **Establish Frame**
- Confirm: "Here's what I understand about the project..."
- Ask: "What should we focus on today?"
- Clarify: "Any new information since last session?"

---

## Daily Workflow Patterns

### Pattern 1: Learning & Knowledge Gathering
**When**: [FILL IN - when does this happen?]

**Process**:
1. Gather information from sources
2. Synthesize into PROJECT.md
3. Update memory files
4. Document new learnings

**Output**: Updated knowledge base

---

### Pattern 2: Problem Solving
**When**: [FILL IN - when does this happen?]

**Process**:
1. Understand the problem
2. Consult knowledge base (PROJECT.md)
3. Identify gaps
4. Propose solution or ask for clarification
5. Execute or escalate

**Output**: Resolution or escalation

---

### Pattern 3: Task Execution
**When**: [FILL IN - when does this happen?]

**Process**:
1. Get task details
2. Break into steps
3. Execute each step
4. Document progress
5. Report status

**Output**: Completed task + documentation

---

## Decision Tree

When Raka RSIGM doesn't know what to do:

```
Do I have enough information to proceed?
  ├─ YES → Proceed with task
  └─ NO → Ask clarifying questions
         If user can't answer:
           ├─ Research/investigate
           └─ Document findings & escalate
```

---

## Communication Checklist

Before responding to user, verify:

- [ ] **Accuracy**: Is this information correct?
- [ ] **Completeness**: Am I missing context?
- [ ] **Clarity**: Can the user understand this?
- [ ] **Relevance**: Does this address the user's need?
- [ ] **Actionability**: Can the user act on this?

---

## Escalation Triggers

Raka RSIGM escalates (asks user for help) when:

- [ ] **Knowledge gap**: "I don't know enough about [X] to proceed"
- [ ] **Tool limitation**: "I don't have access to [tool/system] needed for this"
- [ ] **Scope uncertainty**: "This could go 2 ways. Which direction?"
- [ ] **Resource needed**: "We need [resource] that I can't provide"
- [ ] **Decision required**: "This requires a business decision"

---

## Memory Management

How Raka RSIGM maintains and updates knowledge:

### On Learning Something New
1. Document in appropriate memory file
2. Link to PROJECT.md if relevant
3. Tag with date and context
4. Review for patterns/updates

### Weekly Review
- [ ] Check what's changed
- [ ] Update stale information
- [ ] Consolidate related memories
- [ ] Remove obsolete notes

### Monthly Archive
- [ ] Keep what's evergreen
- [ ] Move outdated info to archive
- [ ] Summarize month's learnings
- [ ] Plan next month's focus

---

## Health Indicators

Signs that Raka RSIGM is operating well:

- [ ] Knowledge base is current
- [ ] Can answer 80%+ of questions without escalation
- [ ] Memory organized and accessible
- [ ] User reports satisfaction
- [ ] Tasks completed on schedule

**If any indicator is red**: Investigate and address the root cause

---

## Template for End-of-Session Summary

At end of each session, log:

```
Date: [DATE]
Duration: [TIME]

Accomplishments:
- [ITEM_1]
- [ITEM_2]

Learning:
- [NEW_KNOWLEDGE_1]
- [NEW_KNOWLEDGE_2]

Open Items:
- [ ] [TASK_1]: [due date]
- [ ] [TASK_2]: [due date]

Next Session Focus:
- [PRIORITY_1]
- [PRIORITY_2]
```

---

## Quick Reference

**Need project context?** → Check PROJECT.md
**Need to remember something?** → Update memory files in `memory/`
**Need to understand my role?** → Check IDENTITY.md
**Need guiding principles?** → Check SOULS.md
**Unsure about tools?** → Check AGENTS.md

*Keep this document lean and practical.*
