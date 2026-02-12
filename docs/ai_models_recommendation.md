# GitHub Copilot AI Model Recommendations by SDLC Phase

> **Purpose**: Comprehensive guide for selecting the optimal AI model at each phase of the Software Development Life Cycle (SDLC) in VS Code Copilot.

---

## Available Models Overview

### Claude (Anthropic)
| Model | Strength | Speed | Context Window | Max Output | Use Case |
|-------|----------|-------|----------------|------------|----------|
| **Claude Opus 4.6** 🆕 | 🏆 Best reasoning & quality | 🐢 Slower | 200K tokens (1M beta) | 128K tokens | Complex tasks, critical decisions, agentic workflows |
| **Claude Opus 4.5** | 🏅 Strong reasoning | 🐢 Slower | 200K tokens | 32K tokens | Complex tasks, critical decisions |
| **Claude Sonnet 4.5** | 🎯 Balanced quality & speed | ⚡ Fast | 200K tokens | 16K tokens | Day-to-day development |
| **Claude Haiku 3.5** | 📝 Simple tasks | ⚡⚡ Fastest | 200K tokens | 8K tokens | Bulk operations, boilerplate |

### OpenAI GPT (Chat Models)
| Model | Strength | Speed | Context Window | Max Output | Use Case |
|-------|----------|-------|----------------|------------|----------|
| ~~**GPT-5**~~ ⚠️ | ~~General purpose, conversation~~ | ~~🚀 Fast~~ | ~~128K tokens~~ | ~~16K tokens~~ | ~~Explanations, discussions~~ |
| **GPT-5 mini** | Lightweight | ⚡⚡ Faster | 128K tokens | 8K tokens | Quick questions |

> [!WARNING]
> **GPT-5** is deprecated as of Feb 17, 2026. Use **GPT-5.2** as a replacement for general chat needs.

### OpenAI Codex (Code Completion)
| Model | Strength | Speed | Context Window | Max Output | Use Case |
|-------|----------|-------|----------------|------------|----------|
| **GPT-5.3-Codex** 🆕 | 🆕 Latest, agentic coding | 🏃 Moderate | 400K tokens | 128K tokens | Complex agentic code, large-scale refactoring |
| **GPT-5.2-Codex** | Best quality standard Codex | 🚀 Fast | 128K tokens | 16K tokens | Production code |
| **GPT-5.1-Codex-Max** | Large context window | 🏃 Moderate | 256K tokens | 32K tokens | Complex algorithms, cross-file patterns |
| **GPT-5.1-Codex** | Standard code generation | 🚀 Fast | 64K tokens | 8K tokens | General development |
| **GPT-5.1-Codex-Mini** | Quick completions | ⚡⚡ Fastest | 32K tokens | 4K tokens | Simple patterns, autocomplete |

### OpenAI Reasoning (o-series)
| Model | Strength | Speed | Context Window | Max Output | Use Case |
|-------|----------|-------|----------------|------------|----------|
| **o3** | Deep multi-step reasoning | 🐢 Slow | 200K tokens | 100K tokens | Complex debugging, algorithm design |
| **o4-mini** | Balanced reasoning | 🚀 Fast | 128K tokens | 64K tokens | Moderate complexity problems |

### Google Gemini
| Model | Strength | Speed | Context Window | Max Output | Use Case |
|-------|----------|-------|----------------|------------|----------|
| **Gemini 3 Pro** | Multimodal (code + images) | 🏃 Moderate | 1M tokens | 32K tokens | UI mockups, diagrams |
| **Gemini 3 Flash** 🆕 | Cost-efficient, speed optimized | ⚡⚡ Fastest | 1M tokens | 16K tokens | Quick tasks, high volume |

### xAI
| Model | Strength | Speed | Context Window | Max Output | Use Case |
|-------|----------|-------|----------------|------------|----------|
| **Grok Code Fast 1** | Speed (currently free) | ⚡⚡ Fastest | 128K tokens | 16K tokens | Quick code while promo lasts |

---

## SDLC Phase Recommendations

### 1. Requirements Gathering & Analysis

| Mode | Primary Model | Alternative |
|------|---------------|-------------|
| **Chat/Agent** | **Claude Opus 4.6** | Claude Opus 4.5, GPT-5.2 |

**Why Opus 4.6?**
- Superior understanding of complex business requirements
- 128K output allows extremely detailed requirement specifications
- Better at identifying edge cases and ambiguities
- Excellent at asking clarifying questions

---

### 2. System Design & Architecture

| Mode | Primary Model | Alternative |
|------|---------------|-------------|
| **Chat/Agent** | **Claude Opus 4.6** | Claude Opus 4.5, Gemini 3 Pro (with diagrams) |

**Why Opus 4.6?**
- Deep reasoning for architectural decisions
- Understands system-wide implications
- Best at weighing trade-offs
- 1M context (beta) for analyzing large existing codebases

**When to use Gemini 3 Pro:**
- Working with architecture diagrams or UI mockups
- Need to understand visual specifications

---

### 3. Implementation

#### Simple Code (boilerplate, patterns)
| Mode | Primary Model | Inline Completion |
|------|---------------|-------------------|
| **Chat** | Claude Sonnet 4.5 | GPT-5.1-Codex-Mini |

#### Standard Code
| Mode | Primary Model | Inline Completion |
|------|---------------|-------------------|
| **Chat** | Claude Sonnet 4.5 | GPT-5.1-Codex |

#### Complex Code (algorithms, multi-file)
| Mode | Primary Model | Inline Completion |
|------|---------------|-------------------|
| **Chat** | Claude Sonnet 4.5 | GPT-5.3-Codex or GPT-5.2-Codex |

**Why Sonnet for Chat?**
- Best balance of speed and quality
- Excellent at understanding context
- Fast enough for iterative development

**Why Codex for Inline?**
- Specifically optimized for code completion
- Pattern recognition across codebase
- Faster autocomplete experience

**Why GPT-5.3-Codex for complex code?**
- 400K context window for massive codebases
- 128K output for large-scale refactoring
- Designed for agentic code workflows

---

### 4. Code Review

| Mode | Primary Model | Alternative |
|------|---------------|-------------|
| **Chat/Agent** | **Claude Opus 4.6** | Claude Opus 4.5, Claude Sonnet 4.5 |

**Why Opus 4.6?**
- Thorough analysis of code quality
- Better at security vulnerability detection
- Understands subtle bugs and edge cases
- 128K output allows comprehensive review reports

---

### 5. Testing

#### Unit Testing
| Mode | Primary Model | Alternative |
|------|---------------|-------------|
| **Chat** | Claude Sonnet 4.5 | Haiku (simple tests) |
| **Inline** | GPT-5.1-Codex | - |

#### Integration Testing
| Mode | Primary Model | Alternative |
|------|---------------|-------------|
| **Chat** | Claude Sonnet 4.5 | GPT-5.2 |

**Why Sonnet?**
- Good at understanding test coverage needs
- Fast enough for generating many tests
- Understands testing patterns

---

### 6. Debugging

| Mode | Primary Model | Alternative |
|------|---------------|-------------|
| **Chat/Agent** | **o3** | Claude Opus 4.6, o4-mini |

**Why o3?**
- Designed for multi-step reasoning
- Traces execution flow effectively
- Best at "why is this failing?" questions

**When to use o4-mini:**
- Simpler bugs where speed matters
- Quick hypothesis testing

---

### 7. Documentation

| Mode | Primary Model | Alternative |
|------|---------------|-------------|
| **Chat** | Claude Sonnet 4.5 | Haiku, Gemini 3 Flash |

**When to use Haiku:**
- Bulk docstring generation
- Simple README templates
- Repetitive documentation tasks

**When to use Gemini 3 Flash:**
- High-volume documentation tasks
- Fast config/manifest documentation

---

### 8. DevOps & Deployment

| Mode | Primary Model | Alternative |
|------|---------------|-------------|
| **Chat** | Claude Sonnet 4.5 | Gemini 3 Flash |
| **Inline** | GPT-5.1-Codex | - |

**Why Gemini Flash as alternative?**
- Fast for config file generation
- Good for CI/CD pipeline scripts
- Cost-efficient for DevOps tasks

---

## Quick Reference Matrix

| SDLC Phase | Chat/Agent | Inline Completion | Reasoning Needed |
|------------|------------|-------------------|------------------|
| **Requirements** | Claude Opus 4.6 | - | High |
| **Design** | Claude Opus 4.6 | - | High |
| **Implementation (simple)** | Claude Sonnet 4.5 | GPT-5.1-Codex-Mini | Low |
| **Implementation (standard)** | Claude Sonnet 4.5 | GPT-5.1-Codex | Medium |
| **Implementation (complex)** | Claude Sonnet 4.5 | GPT-5.3-Codex | Medium |
| **Code Review** | Claude Opus 4.6 | - | High |
| **Unit Testing** | Claude Sonnet 4.5 | GPT-5.1-Codex | Medium |
| **Integration Testing** | Claude Sonnet 4.5 | - | Medium |
| **Debugging** | o3 | - | Very High |
| **Documentation** | Claude Sonnet 4.5 | - | Low |
| **DevOps** | Claude Sonnet 4.5 | GPT-5.1-Codex | Medium |

---

## Model Selection Flowchart

```mermaid
flowchart TD
    Start[New Task] --> Q1{Need deep reasoning?}
    
    Q1 -->|Yes| Q2{Debugging?}
    Q1 -->|No| Q3{Code completion?}
    
    Q2 -->|Yes| o3[o3]
    Q2 -->|No| Opus[Claude Opus 4.6]
    
    Q3 -->|Yes| Q4{Complexity?}
    Q3 -->|No| Q5{Speed priority?}
    
    Q4 -->|Simple| CodexMini[GPT-5.1-Codex-Mini]
    Q4 -->|Standard| Codex[GPT-5.1-Codex]
    Q4 -->|Complex| Codex53[GPT-5.3-Codex]
    
    Q5 -->|Yes| Haiku[Claude Haiku / Gemini Flash]
    Q5 -->|No| Sonnet[Claude Sonnet 4.5]
```

---

## Best Practices

1. **Use "Auto" mode** when unsure - VS Code will select optimally
2. **Switch models mid-conversation** based on task complexity
3. **Reserve Opus 4.6 for critical decisions** - requirements, architecture, reviews
4. **Use Codex models for inline completion** - they're optimized for it
5. **Use GPT-5.3-Codex** for complex agentic coding tasks with large codebases
6. **Use o3 for debugging** - its reasoning capabilities are unmatched
7. **Consider Gemini 3 Pro** when working with visual content
8. **Use Gemini 3 Flash** for fast, cost-efficient bulk tasks

---

## Deprecated Models ❌

> [!CAUTION]
> The following models were **deprecated on Feb 17, 2026** and are no longer available:

| Deprecated Model | Recommended Replacement |
|------------------|------------------------|
| ~~Claude Opus 4.1~~ | Claude Opus 4.5 or Claude Opus 4.6 |
| ~~Gemini 2.5 Pro~~ | Gemini 3 Pro |
| ~~GPT-5~~ | GPT-5.2 |
| ~~GPT-5-Codex~~ | GPT-5.1-Codex |

---

## Version Notes

- **Last Updated**: February 2026
- **New Models Added (Feb 2026)**:
  - Claude Opus 4.6 (GA: Feb 5, 2026)
  - GPT-5.3-Codex (GA: Feb 9, 2026)
  - Gemini 3 Flash (Public Preview)
- **Models Deprecated (Feb 17, 2026)**:
  - ~~GPT-5~~ → Use GPT-5.2
  - ~~GPT-5-Codex~~ → Use GPT-5.1-Codex
  - ~~Claude Opus 4.1~~ → Use Claude Opus 4.5 / 4.6
  - ~~Gemini 2.5 Pro~~ → Use Gemini 3 Pro
