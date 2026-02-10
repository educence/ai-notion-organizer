# AI/LLM Notion Organizer - Living Document

**Repo**: [https://github.com/educence/ai-notion-organizer](https://github.com/educence/ai-notion-organizer) [cite:35]
**Owner**: educence [cite:34]

Duplicate this README to Notion as your master dashboard. Links to D files, agents, projects. Updated live from GUARDIAN ecosystem specs.[file:2]

## Master Dashboard
- [Projects DB Template](#projects)
- [Agents DB](#agents)
- [Tasks Kanban](#tasks)
- [D Schemas Embed](#schemas)[file:3]

## File Structure
```
AI_Lab/
├── agents/ (repogithub.md)
├── schemas/ (capability_registry.sql)[file:3]
├── projects/ (PAOR loops)
├── prompts/ (templates)[web:14]
└── monitoring/ (auditlog)
```
[file:1][web:25]

## Agents Database (Living Docs)

| Agent | Role | Tasks | Reliability | Site/Endpoint | Status |
|-------|------|-------|-------------|---------------|--------|
| GUARDIAN | Orchestrator | Semantic routing, PAOR | Dynamic (D1 score) | Workers.dev | Active[file:2] |
| repogithub | GitHub | clone, lint, test, build, audit | reliabilityscore | MCPv1 | Concurrency:5[file:2] |
| repogitlab | GitLab | lint, test, sync | Track in auditlog | Rate:300/min | Concurrency:3 |
| repogitea | Gitea | health, clone | Fallback | Internal | Low retry[file:2] |
| repogeneric | Generic | clone, health | Basic | Any Git | Manual review |
| CODEX | (TBD) | Linting? | Query registry[file:1] | - | Inventory needed |
| BUILDAGENT | Builds | Docker/CI | - | - | [file:1] |

**Update**: Query `SELECT * FROM capabilityregistry` for scores.[file:3]

## Projects DB Example
- **PAOR Loop Template**:
  1. Plan: Embed task
  2. Act: Route to agent
  3. Observe: Audit log
  4. Revise: KG update[file:2]

## D Files Integration
Embed schemas:
```sql
-- capability_registry[file:3]
CREATE TABLE capabilityregistry (
  agentid TEXT,
  tasktype TEXT,
  reliabilityscore REAL
);
```

## Notion Tips
- /ai summarize
- Synced blocks for agents
- Relations: Task → Agent → Project[web:23][web:24]

**Live Update**: Edit here, pull to Notion.