# Prompt Engineering for AI Coding Assistants

## A Comprehensive Guide to Understanding and Optimizing Prompts for VS Code Copilot and Similar Tools

---

## Table of Contents

1. [Introduction](#introduction)
2. [How AI Coding Assistants Work](#how-ai-coding-assistants-work)
3. [The Anatomy of a Prompt](#the-anatomy-of-a-prompt)
4. [Context Gathering Mechanism](#context-gathering-mechanism)
5. [Customization Options](#customization-options)
6. [Best Practices for Writing Prompts](#best-practices-for-writing-prompts)
7. [Prompt Engineering Patterns](#prompt-engineering-patterns)
8. [Practical Examples](#practical-examples)
9. [Common Mistakes to Avoid](#common-mistakes-to-avoid)
10. [Advanced Techniques](#advanced-techniques)
11. [References](#references)

---

## Introduction

AI coding assistants like **GitHub Copilot**, **Gemini Code Assist**, and similar tools have revolutionized how developers write code. These tools leverage Large Language Models (LLMs) to understand your intent and generate relevant code suggestions. However, the quality of output heavily depends on how well you communicate with these tools.

**Prompt Engineering** is the practice of crafting inputs (prompts) that guide AI models to produce accurate, relevant, and high-quality outputs. For coding assistants, this means learning:
- What information the AI uses to generate suggestions
- How to customize the AI's behavior
- How to write effective prompts that yield the best results

This guide provides a comprehensive understanding of how prompts work in coding agents and actionable strategies to optimize your interactions.

---

## How AI Coding Assistants Work

Understanding the internal architecture of AI coding assistants helps you leverage them more effectively.

### Architecture Overview

![AI Coding Assistant Architecture](images/copilot_architecture.png)
*Figure 1: The flow of data through an AI coding assistant*

The process involves several key stages:

### 1. User Input (Code Editor)
The journey begins in your code editor where you:
- Write code that triggers inline suggestions
- Type a chat message asking for help
- Highlight code and request an action (refactor, explain, etc.)

### 2. Context Collection
The AI gathers relevant information from multiple sources:
- **Open Files**: Content of currently open files
- **Cursor Position**: Current line and column
- **Selection**: Any highlighted code
- **Project Structure**: File tree and imports

### 3. Prompt Construction
The system constructs a complete prompt by combining:
- **System Prompt**: Pre-defined instructions that shape AI behavior
- **Context**: Collected information from your workspace
- **User Code**: The actual code you're working with
- **Custom Instructions**: Your personalized settings

### 4. LLM Processing
The constructed prompt is sent to a Large Language Model that:
- Analyzes the combined input
- Generates relevant code or text
- Considers programming patterns and best practices

### 5. Output Generation
The AI returns:
- Code suggestions (inline completions)
- Chat responses with explanations
- Refactored code or bug fixes

---

## The Anatomy of a Prompt

A prompt sent to an AI coding assistant consists of multiple layers. Understanding these layers helps you provide better inputs.

### System Prompt Layer
The **system prompt** is the foundational instruction set that defines the AI's personality, capabilities, and constraints. For example:

```
You are a helpful coding assistant. You should:
- Write clean, efficient, and well-documented code
- Follow best practices for the specified programming language
- Preserve existing code style when making modifications
- Explain your reasoning when asked
```

> [!NOTE]
> Microsoft has open-sourced the GitHub Copilot Chat extension, making system prompts transparent. Studying these provides insights into effective prompt design.

### Context Layer
This includes all gathered information:
```
Current File: user_service.py
Language: Python
Framework: FastAPI
Related Files: models/user.py, utils/auth.py
Selected Code: def create_user(request: UserRequest):
```

### User Input Layer
Your actual request or the code being completed:
```
# TODO: Add input validation and error handling

def create_user(request: UserRequest):
    |  <-- cursor position
```

### Combined Prompt
All layers are merged into a single prompt:
```
[System Instructions]
You are a helpful coding assistant...

[Context]
File: user_service.py
Framework: FastAPI
Related imports: UserRequest, HTTPException

[User Input]
Complete this function with proper validation:
def create_user(request: UserRequest):
```

---

## Context Gathering Mechanism

AI coding assistants are only as good as the context they receive. Understanding how context is gathered helps you provide better information.

![Context Gathering Mechanism](images/context_gathering.png)
*Figure 2: Multiple sources feed into the AI's context window*

### Context Sources

| Source | Description | How to Optimize |
|--------|-------------|-----------------|
| **Open Files** | Content of files currently open in your editor | Keep relevant files open when working on a feature |
| **Cursor Position** | Current line and column number | Position cursor where you want code generated |
| **Selected Code** | Highlighted text in the editor | Select relevant code for refactoring/explanation |
| **Chat History** | Previous messages in the current conversation | Build on previous context in follow-up questions |
| **Custom Instructions** | Project-specific guidelines | Define coding standards and preferences |
| **Codebase Structure** | Import statements, file dependencies | Maintain clean project structure |

### Context Window Limitations

Every AI model has a **context window limit** - the maximum amount of text it can process at once. Common limits:
- **GPT-4**: ~128K tokens
- **Claude**: ~200K tokens
- **Gemini**: ~1M tokens

> [!IMPORTANT]
> When context exceeds the limit, older or less relevant information gets truncated. Be strategic about what context you provide.

### Explicit Context Inclusion

In chat interfaces, you can explicitly add context using special syntax:

| Syntax | Description | Example |
|--------|-------------|---------|
| `#file` | Reference a specific file | `#user_service.py` |
| `#folder` | Reference a directory | `#src/components` |
| `#codebase` | Reference entire codebase | `#codebase` |
| `@workspace` | Reference workspace context | `@workspace` |

Example usage:
```
Looking at #user_service.py and #models/user.py, how can I improve error handling?
```

---

## Customization Options

Modern AI coding assistants offer multiple levels of customization to tailor suggestions to your project's specific needs.

![Customization Options](images/customization_options.png)
*Figure 3: Hierarchy of customization options*

### 1. Repository-Level Instructions

Create a `.github/copilot-instructions.md` file at your repository root:

```markdown
# Project Coding Guidelines

## Technology Stack
- Python 3.11 with FastAPI
- PostgreSQL with SQLAlchemy ORM
- Redis for caching
- Docker for containerization

## Coding Standards
- Use type hints for all function parameters and returns
- Follow PEP 8 style guide
- Write docstrings in Google format
- Maximum function length: 50 lines

## Project-Specific Patterns
- Use dependency injection for services
- All database operations go through repository classes
- API responses use Pydantic models
- Errors should be raised as HTTPException

## Forbidden Patterns
- No raw SQL queries
- No global variables
- No print statements (use logging)
```

To enable this in VS Code, add to your settings:
```json
{
    "github.copilot.chat.codeGeneration.useInstructionFiles": true
}
```

### 2. User-Level Instructions

Personal preferences that apply across all projects. Configure in VS Code settings:

```json
{
    "github.copilot.chat.codeGeneration.instructions": [
        "Always include error handling",
        "Prefer functional programming patterns",
        "Use descriptive variable names",
        "Add inline comments for complex logic"
    ]
}
```

### 3. Path-Specific Instructions

Create `.instructions.md` files for specific file types or directories:

**`.github/instructions/api.instructions.md`**
```yaml
---
applyTo: "**/api/**/*.py"
---

For API endpoints:
- Always validate request data
- Include OpenAPI documentation
- Return consistent error responses
- Log all incoming requests
```

**`.github/instructions/tests.instructions.md`**
```yaml
---
applyTo: "**/tests/**/*.py"
---

For test files:
- Use pytest fixtures for setup
- Follow Arrange-Act-Assert pattern
- Include edge cases and error scenarios
- Mock external dependencies
```

### 4. Prompt Files

Reusable, task-specific prompt templates (`.prompt.md`):

**`prompts/create-api-endpoint.prompt.md`**
```markdown
# Create REST API Endpoint

## Context
Technology: FastAPI with Python
Database: SQLAlchemy ORM

## Requirements
Create a new API endpoint that:
1. Handles CRUD operations
2. Includes proper validation
3. Has OpenAPI documentation
4. Returns appropriate HTTP status codes

## Template Structure
```python
@router.{method}("/{path}")
async def {function_name}(
    request: {RequestModel},
    db: Session = Depends(get_db)
) -> {ResponseModel}:
    """
    {Docstring with description}
    """
    # Implementation
```
```

### Settings Comparison Table

| Level | Scope | File Location | Best For |
|-------|-------|--------------|----------|
| Repository | All team members | `.github/copilot-instructions.md` | Team standards, project architecture |
| User | Personal preference | VS Code settings | Individual coding style |
| Path-Specific | Certain file types | `.github/instructions/*.instructions.md` | Component-specific rules |
| Prompt Files | Single task | `*.prompt.md` anywhere | Reusable templates |

---

## Best Practices for Writing Prompts

Effective prompts dramatically improve AI output quality. Follow these proven practices:

![Best Practices for Prompt Engineering](images/prompt_best_practices.png)
*Figure 4: Six key principles for effective prompts*

### 1. Be Specific and Detailed

❌ **Vague Prompt:**
```
Write a function to process data
```

✅ **Specific Prompt:**
```
Write a Python function that:
- Takes a list of dictionaries containing user data
- Filters users older than 18
- Sorts by 'last_name' key alphabetically
- Returns a list of formatted strings: "LastName, FirstName (Age)"
- Handles missing keys gracefully with defaults
- Include type hints and docstring
```

### 2. Provide Context

Always assume the AI knows nothing about your project:

❌ **Without Context:**
```
Add validation to this function
```

✅ **With Context:**
```
I'm building a REST API with FastAPI for a banking application.
This function handles money transfers between accounts.
Security is critical - we need to validate:
- Account numbers are valid format (10 digits)
- Transfer amount is positive and doesn't exceed account balance
- Sender and receiver are different accounts
- User has permission to transfer from the sender account

Here's the current function:
[paste code]

Add comprehensive validation with clear error messages.
```

### 3. Use Examples (Few-Shot Prompting)

Show the AI what you want:

```
Create API error responses following this pattern:

Example 1:
Input: User not found
Output: {"error": "NOT_FOUND", "message": "User with ID 123 not found", "status": 404}

Example 2:
Input: Invalid email format
Output: {"error": "VALIDATION_ERROR", "message": "Invalid email format", "status": 400}

Now create responses for:
- Insufficient permissions
- Rate limit exceeded
- Database connection failed
```

### 4. Define Output Format

Specify exactly how you want the response:

```
Generate a Python class for user management.

OUTPUT FORMAT:
1. Class definition with docstring
2. __init__ method with type hints
3. Three methods: create, update, delete
4. Each method should:
   - Have type hints
   - Include docstring with Args and Returns
   - Have error handling
   - Log important actions
5. At the end, provide example usage
```

### 5. Break Down Complex Tasks

Instead of one large request, decompose:

```
# Step 1
"First, design the database schema for a blog system with posts, 
comments, and users. Just show me the SQLAlchemy models."

# After reviewing Step 1
"Now create the repository layer for CRUD operations on these models."

# After reviewing Step 2
"Create FastAPI endpoints that use these repositories."

# After reviewing Step 3
"Add authentication middleware to protect these endpoints."
```

### 6. Assign a Persona

Tell the AI to act as a specific expert:

```
Act as a Senior Security Engineer reviewing Python code.

Analyze this authentication function for:
- SQL injection vulnerabilities
- Password handling issues
- Session management problems
- Input sanitization gaps
- Timing attack vectors

For each issue found:
1. Explain the vulnerability
2. Show the problematic code
3. Provide a secure alternative
4. Rate severity (Low/Medium/High/Critical)
```

### Prompt Quality Comparison

![Basic vs Engineered Prompt](images/prompt_comparison.png)
*Figure 5: The dramatic difference between basic and engineered prompts*

---

## Prompt Engineering Patterns

Understanding common patterns helps you structure prompts effectively for different scenarios.

![Prompt Engineering Patterns](images/prompt_patterns.png)
*Figure 6: Five essential prompt patterns for coding*

### 1. Zero-Shot Prompting

Direct instruction without examples. Best for simple, well-defined tasks:

```
Write a Python function to calculate factorial recursively.
```

**When to use:** Simple tasks, standard patterns, when the AI likely has good training data.

### 2. Few-Shot Prompting

Provide examples to guide the output:

```
Convert these SQL queries to SQLAlchemy:

Example 1:
SQL: SELECT * FROM users WHERE age > 18
SQLAlchemy: User.query.filter(User.age > 18).all()

Example 2:
SQL: UPDATE users SET status = 'active' WHERE id = 5
SQLAlchemy: User.query.filter(User.id == 5).update({'status': 'active'})

Convert:
SQL: SELECT name, email FROM users WHERE status = 'pending' ORDER BY created_at DESC
```

**When to use:** Custom formats, project-specific patterns, non-standard requirements.

### 3. Chain-of-Thought (CoT) Prompting

Ask the AI to reason step by step:

```
Debug this recursive function that calculates Fibonacci numbers.
It's returning incorrect values for n > 10.

Think through this step by step:
1. First, trace through the function for n=5
2. Identify where the logic might fail
3. Consider edge cases
4. Explain the bug
5. Provide the corrected code

def fibonacci(n):
    if n < 2:
        return n
    return fibonacci(n-1) + fibonacci(n-2)
```

**When to use:** Complex debugging, algorithm design, multi-step problems.

### 4. Persona Pattern

Assign a specific role to the AI:

```
You are a database performance expert with 15 years of experience 
optimizing PostgreSQL for high-traffic applications.

Review this query and suggest optimizations:
[paste query]

Consider:
- Index usage
- Query plan analysis
- N+1 query problems
- Caching opportunities
```

**When to use:** Specialized knowledge required, code review, architecture decisions.

### 5. Prompt Chaining

Link multiple prompts where each builds on the previous:

```
# Prompt 1
"Design the data model for an e-commerce shopping cart. 
Return only the Pydantic models."

# Prompt 2 (using output from 1)
"Using these models, create the Cart service class with methods 
for add_item, remove_item, update_quantity, and checkout."

# Prompt 3 (using output from 2)
"Now create comprehensive unit tests for the Cart service. 
Use pytest and include edge cases."
```

**When to use:** Large features, complete workflows, iterative development.

---

## Practical Examples

### Example 1: Generating a REST API Endpoint

**Prompt:**
```
Create a FastAPI endpoint for user registration with these requirements:

Context:
- Python 3.11, FastAPI, SQLAlchemy, Pydantic
- PostgreSQL database
- Use repository pattern (UserRepository already exists)
- Follow project conventions from #copilot-instructions.md

Requirements:
1. POST /api/v1/users/register
2. Request body: email, password, first_name, last_name
3. Validate email format and password strength (min 8 chars, 1 uppercase, 1 number)
4. Check if email already exists
5. Hash password before storage
6. Return user object without password
7. Include OpenAPI documentation

Error Handling:
- 400 for validation errors
- 409 for duplicate email
- 500 for internal errors

Include unit tests using pytest.
```

### Example 2: Code Review Request

**Prompt:**
```
Act as a senior Python developer conducting a code review.

Review this code for:
1. Code quality and readability
2. Error handling completeness
3. Security vulnerabilities
4. Performance issues
5. Test coverage gaps

For each issue:
- Quote the problematic code
- Explain the issue
- Suggest a fix with code example
- Rate severity: Style / Minor / Major / Critical

Code to review:
[paste code]
```

### Example 3: Debugging Assistance

**Prompt:**
```
I'm getting this error in my FastAPI application:

Error Message:
```
sqlalchemy.exc.IntegrityError: (psycopg2.errors.ForeignKeyViolation) 
insert or update on table "orders" violates foreign key constraint "orders_user_id_fkey"
DETAIL:  Key (user_id)=(999) is not present in table "users".
```

Relevant Code:
```python
async def create_order(order_data: OrderCreate, db: Session):
    order = Order(**order_data.dict())
    db.add(order)
    db.commit()
    return order
```

This happens when creating orders through our API.
The user_id comes from the JWT token.

Questions:
1. What's causing this error?
2. How should I validate user existence before creating orders?
3. What's the best practice for this pattern?
```

### Example 4: Refactoring Request

**Prompt:**
```
Refactor this function following SOLID principles:

Current issues:
- Function does too many things (validation, business logic, database, email)
- Hard to test
- No dependency injection
- Error handling is inconsistent

Target state:
- Single responsibility per function
- Dependency injection for services
- Easy to unit test with mocks
- Consistent error handling pattern

Code:
[paste large function]

Provide:
1. Refactored code split into appropriate classes/functions
2. Brief explanation of changes
3. Example unit test showing how to mock dependencies
```

---

## Common Mistakes to Avoid

### 1. Assuming Prior Knowledge

❌ **Bad:**
```
Add the endpoint like we discussed
```

✅ **Good:**
```
Add a POST /api/users endpoint that creates a new user.
Request body should include email, name, and password.
Use the UserCreate schema and UserResponse for the return type.
```

### 2. Being Too Vague

❌ **Bad:**
```
Make this code better
```

✅ **Good:**
```
Improve this code by:
1. Adding error handling for edge cases
2. Using list comprehension instead of loops where appropriate
3. Adding type hints to all parameters and return values
4. Extracting the repeated logic into a helper function
```

### 3. Providing Too Much Irrelevant Context

❌ **Bad:**
```
Here's my entire 500-line file. Fix the login function.
```

✅ **Good:**
```
Fix this login function (lines 45-80). 
The User model has fields: id, email, password_hash.
The verify_password function takes (plain, hashed) and returns bool.

[paste only the relevant function]
```

### 4. Not Specifying Language/Framework

❌ **Bad:**
```
Write a function to connect to a database
```

✅ **Good:**
```
Write a Python function using SQLAlchemy to create a database connection.
Database: PostgreSQL
Use async/await pattern with asyncpg
Include connection pooling with max 20 connections
Handle connection errors gracefully
```

### 5. Ignoring Follow-Up Refinement

❌ **Bad:**
Accepting the first response without improvement

✅ **Good:**
```
This looks good, but please:
1. Add logging for each database operation
2. Use context manager for session handling
3. Include retry logic for transient errors
```

---

## Advanced Techniques

### Context Engineering

Systematically provide targeted project information:

1. **Create Context Files:**
   - `ARCHITECTURE.md` - System design overview
   - `CONVENTIONS.md` - Coding standards
   - `GLOSSARY.md` - Domain-specific terms

2. **Reference in Prompts:**
   ```
   Following our architecture in #ARCHITECTURE.md, 
   create a new microservice for order processing.
   ```

### Prompt Libraries

Build reusable prompt templates for common tasks:

```markdown
<!-- prompts/debug-template.prompt.md -->
# Debug Template

## Error Information
- Error Type: {error_type}
- Error Message: {message}
- Stack Trace: {trace}

## Context
- File: {file}
- Function: {function}
- Line: {line}

## Questions
1. What's causing this error?
2. How can it be fixed?
3. How to prevent similar issues?
```

### Version Control for Instructions

Treat `.github/copilot-instructions.md` as code:
- Review changes in PRs
- Update when architecture changes
- Include team-specific conventions
- Document the "why" behind rules

### Iterative Refinement Strategy

```
Step 1: Get initial implementation
Step 2: Review and request specific improvements
Step 3: Ask for edge cases and error handling
Step 4: Request unit tests
Step 5: Final review for best practices
```

---

## References

### Official Documentation
- [GitHub Copilot Documentation](https://docs.github.com/en/copilot)
- [VS Code Copilot Extension](https://code.visualstudio.com/docs/copilot/overview)
- [Copilot Custom Instructions](https://docs.github.com/en/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot)

### Best Practices Guides
- [OpenAI Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering)
- [Google's Prompt Engineering Guide](https://cloud.google.com/vertex-ai/docs/generative-ai/learn/prompts)
- [Anthropic's Prompt Engineering](https://docs.anthropic.com/claude/docs/prompt-engineering)

### Related Topics
- [System Prompt Design](https://github.blog/2023-06-20-how-to-write-better-prompts-for-github-copilot/)
- [Context Window Management](https://platform.openai.com/docs/guides/text-generation)
- [Agentic AI Patterns](https://www.anthropic.com/research/building-effective-agents)

---

## Summary

Effective prompt engineering for AI coding assistants involves:

1. **Understanding the Architecture** - Know how context is collected and processed
2. **Customizing Appropriately** - Use instruction files at the right scope
3. **Writing Specific Prompts** - Be clear, detailed, and provide examples
4. **Using Patterns** - Apply the right pattern for each task type
5. **Iterating and Refining** - Improve responses through conversation
6. **Avoiding Common Mistakes** - Don't assume knowledge, be specific

By mastering these techniques, you transform AI coding assistants from simple autocomplete tools into powerful development partners.

---

*Document Version: 1.0*  
*Last Updated: January 2026*
