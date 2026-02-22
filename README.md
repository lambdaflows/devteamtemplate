# DevTeam Template

A pre-configured Claude Code multi-agent development template with 9 specialist agents, 20+ skills, and MCP integrations. Clone this repo at the start of any new project to get a fully functional AI-powered dev team out of the box.

## Quick Start

```bash
# 1. Clone the template
git clone git@github.com:lambdaflows/devteamtemplate.git my-project

# 2. Enter the project
cd my-project

# 3. Remove the template's git history and start fresh
rm -rf .git
git init
git add .
git commit -m "Initial commit from devteamtemplate"

# 4. Point to your new repo
git remote add origin git@github.com:your-org/my-project.git
git push -u origin main

# 5. Update CLAUDE.md with your project name and conventions
```

## What's Included

### 9 Specialist Agents

| Agent | Role | Skills |
|-------|------|--------|
| `team-lead` | Architecture & coordination | Code review |
| `aws-specialist` | AWS infrastructure | CDK, cost ops, Terraform |
| `backend-dev` | Server-side development | GitHub ops, MCP builder |
| `frontend-dev` | UI development | Frontend design, web artifacts, webapp testing |
| `db-specialist` | Database engineering | PostgreSQL, pg-aiguide (6 sub-skills) |
| `typescript-dev` | TypeScript expertise | Mastering TypeScript |
| `rust-dev` | Rust development | 20+ Rust skills (ownership, concurrency, FFI, etc.) |
| `test-dev` | Testing | Unit testing, E2E testing, webapp testing |
| `github-ops` | GitHub workflows | PR/issue management, CI/CD |

### MCP Integrations

- **Context7** - Up-to-date library documentation and code examples

### Configuration Files

```
.claude/
  settings.json     # Agent permissions (Read, Glob, Grep, WebSearch, WebFetch)
  agents/            # 9 agent definitions + their skill directories
.mcp.json            # MCP server configurations
CLAUDE.md            # Project-level instructions for all agents
```

## Customization

1. **CLAUDE.md** - Update the project name, conventions, and structure to match your project
2. **Agents** - Add/remove agents in `.claude/agents/` as needed
3. **Skills** - Each agent's skills are in `.claude/agents/<agent-name>/`
4. **MCP servers** - Add more MCP servers in `.mcp.json`
5. **Permissions** - Adjust tool permissions in `.claude/settings.json`
