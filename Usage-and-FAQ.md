# Usage & FAQ

## Usage

TaskPilot accepts a list of tasks and uses an AI agent to analyze and prioritize them.

### Input

A task should provide useful information such as:

* Task description
* Deadline
* Importance
* Context

Example:

```text
Complete mathematics assignment — Deadline: tomorrow — Importance: high
Prepare presentation slides — Deadline: Friday — Importance: medium
Read chapter 5 — Deadline: next week — Importance: low
```

### Workflow

When the user provides tasks, TaskPilot:

1. Validates the input.
2. Analyzes the tasks.
3. Assigns priority levels.
4. Verifies the prioritization.
5. Corrects the result if necessary.
6. Displays the final prioritized tasks.

### Output

The final output includes:

* Task priority
* Reason for the priority
* Recommended next action

### Example Result

```text
1. Complete mathematics assignment
   Priority: HIGH
   Reason: The deadline is closest and the task has high importance.
   Next action: Start the assignment first.

2. Prepare presentation slides
   Priority: MEDIUM
   Reason: The deadline is approaching but is less urgent.
   Next action: Allocate time after the first task.

3. Read chapter 5
   Priority: LOW
   Reason: The deadline is further away.
   Next action: Schedule it after higher-priority tasks.
```

### Error Handling

If invalid or empty input is provided, TaskPilot should report the problem rather than proceeding with unreliable data.

---

# FAQ

### What is TaskPilot?

TaskPilot is an AI-powered task prioritization agent that helps users determine which tasks should be completed first.

### Why use AI for task prioritization?

AI is useful for interpreting task descriptions, comparing urgency and importance, reasoning about deadlines and context, and explaining prioritization decisions.

### Is TaskPilot a full task-management application?

No. The current version is an MVP focused on the core AI-powered prioritization workflow.

### What model does TaskPilot use?

TaskPilot uses the **Llama 3.3 70B** model through **Groq**.

### What technologies are used?

The project uses Python, LangChain, Groq, and Llama 3.3 70B.

### Does TaskPilot verify its own results?

Yes. The agent includes a verification stage and can re-evaluate priorities when a problem is detected.

### Where can I run TaskPilot?

The project includes a Kaggle notebook for demonstration and can also be configured for local Python execution.

### Can I contribute?

Yes. Contributions are welcome. Check `CONTRIBUTING.md` and the GitHub Issues for available tasks.

### Is TaskPilot finished?

The current release is **v0.1.0**, an initial MVP. Future improvements are documented in `ROADMAP.md`.
