# VS Code Copilot Customization: Complete Guide

## A Comprehensive Reference Based on Official Documentation

> **Source**: This document is based on the official VS Code documentation at [code.visualstudio.com/docs/copilot/customization](https://code.visualstudio.com/docs/copilot/customization/overview)

---

## Table of Contents

1. [Overview](#overview)
2. [Customization Options Summary](#customization-options-summary)
3. [Custom Instructions](#1-custom-instructions)
4. [Agent Skills (Preview)](#2-agent-skills-preview)
5. [Prompt Files](#3-prompt-files)
6. [Custom Agents](#4-custom-agents)
7. [Language Models](#5-language-models)
8. [MCP Servers and Tools](#6-mcp-servers-and-tools)
9. [How They Work Together](#how-they-work-together)
10. [Getting Started Guide](#getting-started-guide)

---

## Overview

You can customize GitHub Copilot Chat in VS Code to match your coding practices and project requirements. Set up persistent configurations that automatically apply your preferred context, tools, and guidelines to every conversation.

![VS Code Copilot 6 Customization Options](images/vscode_customization_overview.png)
*Figure 1: The 6 customization options available in VS Code Copilot*

```mermaid
flowchart TB
    subgraph Core["VS Code Copilot Customization"]
        CI["Custom Instructions"]
        AS["Agent Skills"]
        PF["Prompt Files"]
        CA["Custom Agents"]
        LM["Language Models"]
        MCP["MCP Servers"]
    end

    subgraph Benefits["Benefits"]
        B1["Consistent Responses"]
        B2["Project-Specific Rules"]
        B3["Reusable Workflows"]
        B4["Extended Capabilities"]
    end

    CI --> B1
    AS --> B3
    PF --> B3
    CA --> B2
    LM --> B4
    MCP --> B4

    style CI fill:#3498db
    style AS fill:#9b59b6
    style PF fill:#2ecc71
    style CA fill:#e74c3c
    style LM fill:#f39c12
    style MCP fill:#1abc9c
```

---

## Customization Options Summary

| Option | Purpose | File Type | Location | Scope |
|--------|---------|-----------|----------|-------|
| **Custom Instructions** | Define coding guidelines and rules | `.md` | `.github/copilot-instructions.md`, `.instructions.md`, `AGENTS.md` | Automatic or conditional |
| **Agent Skills** | Teach specialized capabilities | Folders with instructions/scripts | `.github/skills/` | Open standard, portable |
| **Prompt Files** | Reusable prompts for common tasks | `.prompt.md` | `.github/prompts/` or user profile | On-demand |
| **Custom Agents** | Specialized AI personas | `.agent.md` | `.github/agents/` or user profile | Switchable |
| **Language Models** | Choose AI models | VS Code settings | Model picker | Per conversation |
| **MCP Servers** | Connect external services | `mcp.json` | `.vscode/mcp.json` | Per workspace |

---

## 1. Custom Instructions

Custom instructions define common guidelines and rules that automatically influence how AI generates code and handles development tasks.

### How It Works

```mermaid
flowchart LR
    subgraph Files["Instruction Files"]
        F1[".github/copilot-instructions.md"]
        F2[".instructions.md files"]
        F3["AGENTS.md"]
    end

    subgraph Processing["How VS Code Uses Them"]
        P1["Collect All Instructions"]
        P2["Combine into Context"]
        P3["Apply to Chat Request"]
    end

    subgraph Result["Effect on AI"]
        R1["AI Follows Guidelines"]
        R2["Consistent Code Style"]
        R3["Project-Specific Rules"]
    end

    F1 --> P1
    F2 --> P1
    F3 --> P1
    P1 --> P2 --> P3
    P3 --> R1
    P3 --> R2
    P3 --> R3
```

![Instruction Files Hierarchy](images/instruction_files_hierarchy.png)
*Figure 2: The three types of instruction files and their scope*

### Types of Instruction Files

#### 1.1 Repository-Wide Instructions (`.github/copilot-instructions.md`)

**When to Use**: Apply the same rules to all chat requests in a workspace.

**Location**: `.github/copilot-instructions.md` at repository root

**How to Enable**:
```json
{
    "github.copilot.chat.codeGeneration.useInstructionFiles": true
}
```

**Example**:
```markdown
# Project Coding Guidelines

## Technology Stack
- Python 3.11 with type hints
- FastAPI for web services
- SQLAlchemy with async support

## Coding Standards
- Follow PEP 8 style guide
- Use Google-style docstrings
- Maximum line length: 100 characters

## Error Handling
- Use try/catch blocks for async operations
- Always log errors with contextual information
- Return appropriate HTTP status codes
```

---

#### 1.2 Path-Specific Instructions (`.instructions.md`)

**When to Use**: Apply different rules to different file types or directories.

**Location**: `.github/instructions/` folder or user profile

**Key Feature**: Use `applyTo` frontmatter with glob patterns

**Format**:
```yaml
---
description: "Optional description"
name: "Optional UI name"
applyTo: "glob-pattern"
---
# Instructions content here
```

**Example - TypeScript Files**:
```markdown
---
applyTo: "**/*.ts,**/*.tsx"
---
# TypeScript Guidelines

- Use TypeScript for all new code
- Use interfaces for data structures
- Prefer immutable data (const, readonly)
- Use optional chaining (?.) and nullish coalescing (??)
```

**Example - Documentation**:
```markdown
---
applyTo: "docs/**/*.md"
---
# Documentation Writing Guidelines

- Use present tense verbs
- Write in second person (you)
- Use headings to organize content
- Include code examples where applicable
```

---

#### 1.3 AGENTS.md Files

**When to Use**: Work with multiple AI agents in your workspace.

**Location**: Root of workspace (or subfolders with experimental setting)

**How to Enable**:
```json
{
    "chat.useAgentsMdFile": true,
    "chat.useNestedAgentsMdFiles": true  // experimental, for subfolders
}
```

**How It Works**: Instructions apply to all AI agents, not just Copilot.

---

#### 1.4 Settings-Based Instructions

For specialized scenarios, use VS Code settings:

| Setting | Purpose |
|---------|---------|
| `github.copilot.chat.reviewSelection.instructions` | Code review guidelines |
| `github.copilot.chat.commitMessageGeneration.instructions` | Commit message format |
| `github.copilot.chat.pullRequestDescriptionGeneration.instructions` | PR description format |

**Example**:
```json
{
    "github.copilot.chat.reviewSelection.instructions": [
        { "file": "guidance/backend-review-guidelines.md" },
        { "file": "guidance/frontend-review-guidelines.md" }
    ],
    "github.copilot.chat.pullRequestDescriptionGeneration.instructions": [
        { "text": "Always include a list of key changes." }
    ]
}
```

---

### Generate Instructions Automatically

VS Code can analyze your workspace and generate instructions:

1. Open Chat view
2. Select **Configure Chat** (gear icon) → **Generate Chat Instructions**
3. Review and edit the generated file

---

## 2. Agent Skills (Preview)

Agent Skills teach Copilot specialized capabilities through folders containing instructions, scripts, and resources.

> **Note**: Currently available in VS Code Insiders only

### Key Features

- **Open Standard**: Works across multiple AI agents (VS Code, GitHub CLI, GitHub Copilot coding agent)
- **Portable**: Share skills across different AI tools
- **Resource-Rich**: Include scripts, examples, and documentation

### How It Works

```mermaid
flowchart TB
    subgraph Skill["Agent Skill Folder"]
        Instructions["SKILL.md"]
        Scripts["scripts/"]
        Examples["examples/"]
        Resources["resources/"]
    end

    subgraph Agents["Compatible Agents"]
        VSCode["VS Code Copilot"]
        CLI["GitHub Copilot CLI"]
        CodingAgent["GitHub Coding Agent"]
    end

    Skill --> VSCode
    Skill --> CLI
    Skill --> CodingAgent
```

### Use Cases

- Create reusable capabilities for testing, debugging, or deployment
- Define specialized workflows
- Share capabilities with the AI community

---

## 3. Prompt Files

Prompt files define reusable prompts for common development tasks. Unlike custom instructions that apply automatically, prompt files are triggered on-demand.

### How It Works

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Chat as Chat View
    participant File as Prompt File
    participant AI as Copilot AI

    Dev->>Chat: Types "/create-component"
    Chat->>File: Loads .prompt.md
    File->>Chat: Returns prompt template
    Chat->>AI: Sends complete prompt
    AI->>Chat: Returns response
    Chat->>Dev: Shows result
```

### File Structure

```yaml
---
description: "Description shown in UI"
name: "Command name"
agent: "ask" | "edit" | "agent" | "<custom-agent>"
model: "Claude Sonnet 4"
tools: ["githubRepo", "search/codebase"]
---
# Prompt body with instructions

Your goal is to [task description].

Requirements:
* Use [file reference](../path/to/file.md)
* Reference tools like #tool:githubRepo
* Use variables like ${selection} or ${file}
```

### Available Variables

| Variable | Description |
|----------|-------------|
| `${workspaceFolder}` | Full workspace path |
| `${file}` | Current file path |
| `${fileBasename}` | Current file name |
| `${selection}` | Selected text |
| `${input:varName}` | User-provided input |
| `${input:varName:placeholder}` | Input with placeholder |

### Example - Generate React Form

```markdown
---
agent: 'agent'
model: GPT-4o
tools: ['githubRepo', 'search/codebase']
description: 'Generate a new React form component'
---
Your goal is to generate a new React form component based on templates.

Ask for the form name and fields if not provided.

Requirements:
* Use form design system: [Form.md](../docs/design-system/Form.md)
* Use `react-hook-form` for state management
* Use `yup` for validation
* Always define TypeScript types
```

### Example - Security Review

```markdown
---
agent: 'ask'
model: Claude Sonnet 4
description: 'Perform a REST API security review'
---
Perform a REST API security review and provide a TODO list.

Check for:
* Authentication and authorization on all endpoints
* Input validation and sanitization
* Rate limiting and throttling
* Logging and monitoring

Return TODO list in Markdown, grouped by priority.
```

### How to Use

1. **Type in Chat**: `/prompt-name` (e.g., `/create-react-form`)
2. **Add arguments**: `/create-react-form formName=MyForm`
3. **Command Palette**: `Chat: Run Prompt`
4. **From Editor**: Open `.prompt.md` file, press play button

### Location

| Type | Location | Scope |
|------|----------|-------|
| Workspace | `.github/prompts/` | Current workspace only |
| User | VS Code profile folder | All workspaces |

---

## 4. Custom Agents

Custom agents configure the AI to adopt different personas for specific development roles. Each agent has its own behavior, tools, and instructions.

### How It Works

```mermaid
flowchart TB
    subgraph Agents["Available Agents"]
        Built["Built-in Agents"]
        Custom["Custom Agents"]
    end

    subgraph Config["Agent Configuration"]
        Tools["Available Tools"]
        Instructions["System Instructions"]
        Model["Preferred Model"]
    end

    subgraph Handoffs["Handoffs Feature"]
        Plan["Plan Agent"]
        Impl["Implement Agent"]
        Review["Review Agent"]
    end

    Custom --> Config
    Plan -->|"handoff"| Impl
    Impl -->|"handoff"| Review
```

![Custom Agents Workflow with Handoffs](images/custom_agents_workflow.png)
*Figure 3: Custom Agents with Handoff workflow - from planning to implementation to review*

### File Structure

**Location**: `.github/agents/` or user profile

**Extension**: `.agent.md`

```yaml
---
description: "Agent description"
name: "Display Name"
tools: ['search', 'fetch', 'githubRepo']
model: "Claude Sonnet 4"
handoffs:
  - label: "Start Implementation"
    agent: "implementation"
    prompt: "Implement the plan outlined above."
    send: false
---
# Agent Instructions

You are in [role] mode. Your task is to [description].

## Guidelines
- [Rule 1]
- [Rule 2]

## Output Format
[Describe expected output]
```

### Handoffs - Sequential Workflows

Handoffs enable guided transitions between agents:

| Workflow | Description |
|----------|-------------|
| **Planning → Implementation** | Generate plan, then hand off to coding |
| **Implementation → Review** | Complete code, then switch to review |
| **Write Tests → Make Pass** | Generate failing tests, then implement |

**Handoff Configuration**:
```yaml
handoffs:
  - label: "Start Implementation"
    agent: implementation
    prompt: "Implement the plan outlined above."
    send: false  # true = auto-submit
```

### Example - Planner Agent

```markdown
---
description: Generate implementation plans
name: Planner
tools: ['fetch', 'githubRepo', 'search', 'usages']
model: Claude Sonnet 4
handoffs:
  - label: Implement Plan
    agent: agent
    prompt: Implement the plan outlined above.
    send: false
---
# Planning Instructions

You are in planning mode. Generate implementation plans only - no code edits.

## Plan Structure
* **Overview**: Brief description of the task
* **Requirements**: List of requirements
* **Implementation Steps**: Detailed steps
* **Testing**: Tests to verify the work
```

### How to Use

1. **Select from Dropdown**: Click agent selector in Chat view
2. **Create New**: Configure Custom Agents → Create new custom agent
3. **Switch Mid-Session**: Change agents as needed
4. **Use Handoffs**: Click handoff buttons after responses

---

## 5. Language Models

Choose from different AI models optimized for specific tasks.

### How It Works

```mermaid
flowchart LR
    subgraph Selection["Model Selection"]
        Picker["Model Picker"]
        Auto["Auto Selection"]
        BYOK["Bring Your Own Key"]
    end

    subgraph Models["Model Types"]
        Fast["Fast Models"]
        Capable["Capable Models"]
        Vision["Vision Models"]
        Custom["Custom/Local"]
    end

    Picker --> Fast
    Picker --> Capable
    Auto --> Fast
    Auto --> Capable
    BYOK --> Custom
```

### Model Selection Options

| Method | Description | Use Case |
|--------|-------------|----------|
| **Manual** | Use model picker in chat | Specific task requirements |
| **Auto** | VS Code selects optimal model | Best performance, avoid rate limits |
| **BYOK** | Your own API key | More models, local compute |

### Auto Model Selection

With "Auto" selected, VS Code:
- Automatically picks optimal model for performance
- Reduces rate limits from excessive usage
- Falls back to 0x multiplier models if needed
- Chooses between Claude Sonnet 4, GPT-5, GPT-5 mini, etc.

### Bring Your Own Key (BYOK)

> **Note**: Not available for Copilot Business/Enterprise

**Benefits**:
- Access hundreds of models from different providers
- Experiment with new/unreleased models
- Use local compute
- Bypass standard rate limits

**Options**:
1. Built-in model providers
2. AI Toolkit extension
3. Language model provider extensions

---

## 6. MCP Servers and Tools

Model Context Protocol (MCP) connects external services and tools to VS Code.

### How It Works

```mermaid
flowchart TB
    subgraph VSCode["VS Code (MCP Client)"]
        Chat["Chat View"]
        Agent["AI Agent"]
    end

    subgraph MCP["MCP Protocol"]
        Discovery["Tool Discovery"]
        Invocation["Tool Invocation"]
        Response["Response Handling"]
    end

    subgraph Servers["MCP Servers"]
        GitHub["GitHub Server"]
        DB["Database Server"]
        FS["File System Server"]
        API["External APIs"]
    end

    Chat --> Agent
    Agent --> MCP
    MCP --> GitHub
    MCP --> DB
    MCP --> FS
    MCP --> API
```

![MCP Architecture](images/mcp_architecture.png)
*Figure 4: Model Context Protocol architecture connecting VS Code to external services*

### Supported Features

| Transport | Description |
|-----------|-------------|
| `stdio` | Local standard input/output |
| `http` | Streamable HTTP |
| `sse` | Server-sent events (legacy) |

| Feature | Description |
|---------|-------------|
| Tools | External capabilities |
| Prompts | Server-provided prompts |
| Resources | External data sources |
| Sampling | AI model interactions |
| Authentication | Secure connections |

### Configuration

**Location**: `.vscode/mcp.json`

**Example**:
```json
{
    "mcpServers": {
        "github": {
            "command": "npx",
            "args": ["-y", "@modelcontextprotocol/server-github"],
            "env": {
                "GITHUB_TOKEN": "${input:github_token}"
            }
        },
        "filesystem": {
            "command": "npx",
            "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/directory"]
        }
    }
}
```

### Using MCP Tools

1. Open Chat view
2. Open tool picker to select available MCP tools
3. Tools auto-invoke based on your prompts
4. Or explicitly reference with `#tool-name`

**Example**:
```
List my GitHub issues from the last week
```

The GitHub MCP server's tools will automatically be invoked.

---

## How They Work Together

```mermaid
flowchart TB
    subgraph Setup["Configuration Layer"]
        CI["Custom Instructions"]
        CA["Custom Agents"]
        LM["Language Models"]
        MCP["MCP Servers"]
    end

    subgraph Execution["Execution Layer"]
        PF["Prompt Files"]
        AS["Agent Skills"]
    end

    subgraph Context["Combined Context"]
        Final["Final Prompt to AI"]
    end

    CI --> Final
    CA --> Final
    PF --> Final
    AS --> Final
    LM --> Final
    MCP --> Final
```

### Priority Order

1. **Prompt File** instructions (most specific)
2. **Custom Agent** tools and instructions
3. **Path-specific** `.instructions.md` files
4. **Repository-wide** `.github/copilot-instructions.md`
5. **User-level** settings

### Combining Customizations

| Scenario | Recommended Combination |
|----------|------------------------|
| Team coding standards | Custom Instructions + Language Model |
| Complex multi-step task | Prompt File + Custom Agent + Handoffs |
| External integrations | MCP Server + Custom Agent |
| Specialized workflow | Agent Skills + Prompt Files |

---

## Getting Started Guide

### Level 1: Basic (5 minutes)

1. **Try different models**: Use model picker in chat
2. **Create basic instructions**: 
   ```bash
   mkdir -p .github
   touch .github/copilot-instructions.md
   ```

### Level 2: Intermediate (15 minutes)

1. **Add path-specific instructions**:
   ```bash
   mkdir -p .github/instructions
   touch .github/instructions/python.instructions.md
   ```

2. **Create a prompt file**:
   ```bash
   mkdir -p .github/prompts
   touch .github/prompts/create-component.prompt.md
   ```

### Level 3: Advanced (30 minutes)

1. **Create a custom agent**:
   ```bash
   mkdir -p .github/agents
   touch .github/agents/planner.agent.md
   ```

2. **Configure MCP servers**:
   ```bash
   mkdir -p .vscode
   touch .vscode/mcp.json
   ```

### Recommended Project Structure

```
your-project/
├── .github/
│   ├── copilot-instructions.md     # Repository-wide guidelines
│   ├── instructions/
│   │   ├── python.instructions.md  # Python-specific rules
│   │   ├── typescript.instructions.md
│   │   └── docs.instructions.md    # Documentation rules
│   ├── prompts/
│   │   ├── create-component.prompt.md
│   │   ├── security-review.prompt.md
│   │   └── generate-tests.prompt.md
│   └── agents/
│       ├── planner.agent.md
│       ├── implementer.agent.md
│       └── reviewer.agent.md
├── .vscode/
│   └── mcp.json                    # MCP server configuration
└── AGENTS.md                       # Multi-agent instructions (optional)
```

---

## Quick Reference

### File Extensions

| Extension | Purpose |
|-----------|---------|
| `.github/copilot-instructions.md` | Repository-wide instructions |
| `*.instructions.md` | Path-specific instructions |
| `*.prompt.md` | Reusable prompts |
| `*.agent.md` | Custom agents |
| `AGENTS.md` | Multi-agent instructions |

### Key Settings

| Setting | Purpose |
|---------|---------|
| `github.copilot.chat.codeGeneration.useInstructionFiles` | Enable instruction files |
| `chat.useAgentsMdFile` | Enable AGENTS.md |
| `chat.promptFilesLocations` | Custom prompt file locations |
| `chat.instructionsFilesLocations` | Custom instruction locations |

### Commands

| Command | Purpose |
|---------|---------|
| `Chat: New Instructions File` | Create instruction file |
| `Chat: New Prompt File` | Create prompt file |
| `Chat: New Custom Agent` | Create custom agent |
| `Chat: Run Prompt` | Execute a prompt file |

---

## Related Resources

- [Official VS Code Copilot Customization](https://code.visualstudio.com/docs/copilot/customization/overview)
- [Custom Instructions Documentation](https://code.visualstudio.com/docs/copilot/customization/custom-instructions)
- [Prompt Files Documentation](https://code.visualstudio.com/docs/copilot/customization/prompt-files)
- [Custom Agents Documentation](https://code.visualstudio.com/docs/copilot/customization/custom-agents)
- [Language Models Documentation](https://code.visualstudio.com/docs/copilot/customization/language-models)
- [MCP Servers Documentation](https://code.visualstudio.com/docs/copilot/customization/mcp-servers)
- [Awesome Copilot Repository](https://github.com/github/awesome-copilot)

---

*Document Version: 1.0*  
*Based on VS Code 1.106+ Documentation*  
*Last Updated: January 2026*
