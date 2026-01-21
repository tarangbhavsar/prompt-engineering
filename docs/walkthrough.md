# Walkthrough: Understanding AI Coding Assistant Prompts

## Welcome!

This walkthrough will help you quickly understand how prompts work in AI coding assistants like VS Code Copilot and how to get the best results from them.

---

## Quick Start Guide

### Step 1: Understand the Basics (5 min)

AI coding assistants work by:
1. **Collecting context** from your code editor
2. **Constructing a prompt** combining system instructions + context + your input
3. **Processing** through a Large Language Model (LLM)
4. **Returning suggestions** as code or explanations

![Architecture Overview](images/copilot_architecture.png)

**Key Insight:** The AI only knows what you tell it, plus what it can automatically gather from your open files.

---

### Step 2: Understand Context Sources (5 min)

The AI gathers information from multiple sources:

![Context Sources](images/context_gathering.png)

| Source | What It Provides |
|--------|------------------|
| **Open Files** | Code from currently open tabs |
| **Cursor Position** | Location where you're typing |
| **Selected Code** | Highlighted text |
| **Chat History** | Previous messages in conversation |
| **Custom Instructions** | Your configuration files |
| **Codebase Structure** | Project organization |

**Pro Tip:** Keep relevant files open when asking for help - they'll be included as context!

---

### Step 3: Set Up Custom Instructions (10 min)

Create a file at `.github/copilot-instructions.md`:

```markdown
# Project Coding Guidelines

## Technology Stack
- Python 3.11
- FastAPI
- SQLAlchemy

## Coding Standards
- Use type hints everywhere
- Follow PEP 8
- Write docstrings for all functions

## Patterns to Use
- Repository pattern for database operations
- Dependency injection for services
```

Then enable in VS Code settings:
```json
{
    "github.copilot.chat.codeGeneration.useInstructionFiles": true
}
```

![Customization Options](images/customization_options.png)

---

### Step 4: Write Better Prompts (10 min)

Follow these key principles:

![Best Practices](images/prompt_best_practices.png)

#### Quick Examples:

**❌ Vague:**
```
Write a function
```

**✅ Specific:**
```
Write a Python function that:
- Takes a list of user dictionaries
- Filters users older than 18
- Returns sorted by last name
- Include type hints and docstring
```

---

### Step 5: Use the Right Pattern (5 min)

![Prompt Patterns](images/prompt_patterns.png)

| Pattern | When to Use | Example Start |
|---------|-------------|---------------|
| **Zero-Shot** | Simple, clear tasks | "Write a..." |
| **Few-Shot** | Custom formats | "Here are examples..." |
| **Chain-of-Thought** | Complex debugging | "Think step by step..." |
| **Persona** | Expert-level advice | "Act as a senior..." |
| **Chaining** | Large features | "First, design... Then, implement..." |

---

### Step 6: See the Difference (5 min)

![Prompt Comparison](images/prompt_comparison.png)

**The difference is dramatic!**
- Basic prompts → generic, low-quality output
- Engineered prompts → specific, high-quality output

---

## Common Scenarios

### Scenario 1: Need Help with Code

```
I'm building a REST API with FastAPI.
I need to create a user registration endpoint that:
- Validates email format
- Checks password strength
- Returns appropriate error messages
- Uses the existing UserRepository

Here's my current User model:
[paste model code]
```

### Scenario 2: Debugging an Error

```
I'm getting this error:
[paste exact error message]

In this function:
[paste function code]

This happens when:
[describe the trigger condition]

Expected behavior:
[describe what should happen]
```

### Scenario 3: Code Review

```
Act as a senior Python developer.
Review this code for:
1. Security issues
2. Performance problems
3. Code style improvements

[paste code]

For each issue, show the fix with code.
```

---

## Document Map

| Document | Purpose | Read When |
|----------|---------|-----------|
| **Prompt.md** | Complete reference guide | Deep learning |
| **architecture.md** | Technical details | Understanding internals |
| **tech_stack.md** | Tool comparisons | Choosing tools |
| **planning.md** | Project history | Contributing |
| **walkthrough.md** | Quick start (you're here!) | Getting started |

---

## Cheat Sheet

### Context Syntax (in Chat)
- `#filename` - Reference a file
- `#folder` - Reference a folder  
- `@workspace` - Reference workspace

### Customization Hierarchy
1. Path-specific (`.instructions.md`) - Highest priority
2. Repository (`.github/copilot-instructions.md`)
3. User (VS Code settings)
4. Organization (if applicable)

### Prompt Structure Template
```
[Context]
Project: {description}
Technology: {stack}
Current file: {purpose}

[Task]
I need to {specific action}

[Requirements]
- {requirement 1}
- {requirement 2}

[Constraints]
- {constraint 1}
- {constraint 2}

[Output Format]
{how you want the response}
```

---

## Next Steps

1. ✅ Read this walkthrough
2. 📖 Explore [Prompt.md](Prompt.md) for detailed guidance
3. 🔧 Set up your custom instructions file
4. 🧪 Practice with the example prompts
5. 📈 Iterate and improve your prompt skills

---

*Happy Coding with AI! 🚀*

*Document Version: 1.0*  
*Last Updated: January 2026*
