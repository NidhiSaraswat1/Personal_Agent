```markdown
# Personal AI Workflow Repo

This repository contains an AI‑powered workflow system built around a central **Personal Agent**, with several specialized sub‑workflows to manage different aspects of daily life.

## Overview

The system is built as a modular workflow architecture:

- **Personal Agent** – Main orchestrator that interprets user requests and routes tasks to the appropriate sub‑workflows.
- **Email Workflow** – Handles reading, drafting, prioritizing, and responding to emails.
- **Calendar Agent** – Manages events, scheduling, reminders, and availability across calendars.
- **Research Agent** – Performs web‑based research, summarizes information, and prepares structured reports.
- **Travel Agent** – Curates a list of cheapest flights from one destination to another.
## How to Use

1. Run the main workflow: `personal_agent`.  
2. The agent will automatically call the relevant sub‑workflow based on the user’s request.  
3. For focused tasks, you can also run individual sub‑workflows directly:
   - `email_workflow`
   - `calendar_agent`
   - `research_agent`
   - `travel_agent`

## File Structure

- `personal agent.json` – Core orchestrator workflow (AI‑driven routing and task planning).
- `email workflow.json` – Workflow for email‑related tasks.
- `calendar agent.json` – Workflow for calendar and scheduling tasks.
- `research agent.json` – Workflow for research and information‑gathering tasks.
- `travel agent.json` – Workflow for travel‑planning tasks.

## Notes

- Make sure all workflows share the same environment variables (e.g., API keys and credentials).  
- Sub‑workflows can be extended, replaced, or fine‑tuned without changing the core logic of the Personal Agent.  
```
