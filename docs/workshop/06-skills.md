# Module 6: Agent Skills

## Prerequisites

- Completed Modules 1-5
- Understanding of Markdown and YAML frontmatter
- A project to practice with

## Learning Objectives

- Understand the Agent Skills framework
- Create project-specific skills
- Create personal skills for cross-project use
- Discover and install community skills
- Use progressive disclosure for efficient context

## Concepts

### What are Agent Skills?

Skills are specialized capabilities that:
- Work across multiple AI agents (Copilot CLI, VS Code, coding agent)
- Reduce repetition - create once, use everywhere
- Load progressively - only relevant content enters context
- Use the open format documented at agentskills.io and can be shared as complete skill directories

### Skills vs Instructions vs Agents

| Feature | Instructions | Skills | Agents |
|---------|--------------|--------|--------|
| Scope | Coding standards | Capabilities | Personas |
| Trigger | Always applied | On-demand | Explicitly invoked |
| Location | `.github/` | `.github/skills/` | `.github/agents/` |
| Context | Full file loaded | Progressive loading | Full profile loaded |

### Skill Discovery Levels

```
Level 1: Discovery → Copilot uses name/description or dynamically retrieves relevant skills
Level 2: Instructions → Copilot loads SKILL.md body (when relevant)
Level 3: Resources → Copilot accesses supporting files (as needed)
```

`--dynamic-retrieval skills=on|off` controls embeddings-based skill retrieval and **persists** the choice. Do not assume every skill's metadata always enters context; inspect `/skills` and actual skill-loading calls.

### Built-in Skills

> Copilot CLI ships with built-in skills that are always available without any configuration:
>
> - `customize-cloud-agent` — configuring the Copilot cloud agent environment, including `copilot-setup-steps.yml`, preinstalled tools and dependencies, runners, and settings
> - `discover-resources` — finding a public MCP server or public skill you could add for an unavailable external capability, such as database access, accessible PDF reports, cloud costs, or architecture diagrams
> - `github-pr-media` — uploading an image or video to GitHub's user attachments API and embedding it in a pull request description or comment
> - `pr-stack` — managing GitHub pull request stacks: creating, splitting, extending, restacking, rebasing, or merging dependent PRs using Git branches/worktrees and native GitHub Stack linking
>
> Built-in skills are listed alongside project and personal skills in the `/skills` view and in `copilot skill list`, which groups skills by source. `discover-resources` is reserved for the runtime discovery search and is not offered as a user-selectable skill, so it does not appear in that listing. Built-in skills cannot be deleted with `copilot skill remove`, but they can be turned off with `copilot skill disable <name>` from the shell or from the `/skills` view inside a session, and a project or personal skill with the same name overrides the built-in.

### Managing Skills from the Shell

Use the `copilot skill` command to add, list, and remove skills without starting an interactive session:

```bash
# Add a directory of skills
copilot skill add ~/my-custom-skills

# Add a skill from a local SKILL.md file
copilot skill add ./my-skill/SKILL.md

# Add a skill to the current project
copilot skill add --project ./my-skill/SKILL.md

# Add a skill from a URL
copilot skill add https://example.com/my-skill/SKILL.md

# List all skills
copilot skill list
copilot skill list --json

# Remove a personal or project skill shown by `skill list` (.github/skills, .agents/skills,
# .claude/skills), or unregister a custom directory
copilot skill remove my-skill
copilot skill remove ~/my-custom-skills

# Turn a discovered skill off or back on without removing it
copilot skill disable my-skill
copilot skill enable my-skill
```

Skills provided by a plugin or by the built-in set cannot be removed this way — disable them instead.

Skills are discovered from project directories (`.github/skills/`, `.agents/skills/`, `.claude/skills/`), personal directories (`~/.copilot/skills/`, `~/.agents/skills/`), installed plugins, and custom directories added with `copilot skill add <directory>`. When `COPILOT_HOME` is set, personal Copilot skills live in `$COPILOT_HOME/skills/` and `~/.agents/skills/` is not searched.

## Hands-On Exercises

> [!TIP]
> To get back to your shell between steps, use `/exit`. If other sidebar sessions keep the CLI open, press `Ctrl+D` at an empty prompt.

Paths such as `~/any-project` mean an existing project of your choice. Substitute its actual path before running an example.

### Exercise 1: Create a Project Skill

**Goal:** Build a skill for generating API documentation.

**Steps:**

1. Create the skills directory:
 ```bash
 mkdir -p .github/skills/api-docs
 ```

2. Create the skill definition file at `.github/skills/api-docs/SKILL.md` with the following contents:
 ~~~markdown
 ---
 name: api-docs
 description: Generates comprehensive API documentation from source code. Use when asked to document APIs, create OpenAPI specs, or write endpoint documentation.
 ---

 # API Documentation Generator

 You are an expert technical writer specializing in API documentation.

 ## Capabilities
 - Generate OpenAPI/Swagger specifications
 - Write human-readable API guides
 - Create request/response examples
 - Document authentication flows

 ## Documentation Style
 - Use clear, concise language
 - Include code examples in multiple languages
 - Document all parameters with types and descriptions
 - Include error responses and status codes

 ## Output Format

 ### For OpenAPI specs:
 ```yaml
 openapi: <openapi-version>
 info:
   title: API Name
   version: <api-version>
 paths:
   /resource:
     get:
       summary: Short description
       parameters: []
       responses:
         '200':
           description: Success
 ```

 ### For Markdown documentation:
 ````markdown
 ## Endpoint Name

 `METHOD /path`

 ### Description
 Brief description of what this endpoint does.

 ### Parameters
 | Name | Type | Required | Description |
 |------|------|----------|-------------|

 ### Response
 ```json
 { "example": "response" }
 ```
 ````

 ## Instructions
 1. First, examine the source code to understand the API structure
 2. Identify all endpoints, parameters, and response types
 3. Generate documentation following the style guide above
 4. Include practical examples that users can copy-paste
 ~~~

3. Test the skill:
 ```bash
 copilot
 ```
 ```
 Document the API endpoints in this project
 ```

4. Copilot may select the api-docs skill automatically. Verify an actual skill-loading call, not just documentation that resembles its style. If it is not selected, ask: `Use the /api-docs skill to document the API endpoints in this project`.

**Expected Outcome:**
API documentation generated following your skill's style guide.
Confirm the skill was loaded; a matching output format alone is not evidence of dispatch.

### Exercise 2: Create a Testing Skill with Resources

**Goal:** Build a skill with supporting example files.

**Steps:**

1. Create the skill directory:
 ```bash
 mkdir -p .github/skills/test-writer
 ```

2. Create the skill file at `.github/skills/test-writer/SKILL.md` with the following contents:

 ~~~markdown
 ---
 name: test-writer
 description: Writes comprehensive unit and integration tests. Use when asked to create tests, improve test coverage, or write test cases.
 ---

 # Test Writing Specialist

 You are a QA engineer who writes thorough, maintainable tests.

 ## Testing Philosophy
 - Test behavior, not implementation
 - One assertion concept per test
 - Use descriptive test names
 - Follow the AAA pattern (Arrange, Act, Assert)

 ## Framework Detection
 Detect the testing framework from:
 - `package.json` dependencies (Jest, Mocha, Vitest)
 - `pytest.ini` or `pyproject.toml` (pytest)
 - `Cargo.toml` (Rust tests)
 - Existing test files

 ## Test Categories
 1. **Unit tests** - Test individual functions in isolation
 2. **Integration tests** - Test component interactions
 3. **Edge cases** - Test boundaries and error conditions

 ## Examples
 See `examples/` directory for framework-specific templates.

 ## Commands
 - Run tests: Check `package.json` scripts or use framework defaults
 - Coverage: Look for coverage configuration

 ## DO NOT
 - Remove failing tests without understanding why
 - Skip edge cases
 - Create tests that depend on external services without mocking
 ~~~

3. Add example templates:
 ```bash
 mkdir -p .github/skills/test-writer/examples

 cat > .github/skills/test-writer/examples/jest.ts << 'EOF'
 import { describe, it, expect, beforeEach } from '@jest/globals';
 import { MyService } from '../src/my-service';

 describe('MyService', () => {
 let service: MyService;

 beforeEach(() => {
 service = new MyService();
 });

 describe('methodName', () => {
 it('should return expected value for valid input', () => {
 // Arrange
 const input = 'valid';

 // Act
 const result = service.methodName(input);

 // Assert
 expect(result).toBe('expected');
 });

 it('should throw error for invalid input', () => {
 // Arrange
 const input = null;

 // Act & Assert
 expect(() => service.methodName(input)).toThrow('Invalid input');
 });
 });
 });
 EOF

 cat > .github/skills/test-writer/examples/pytest.py << 'EOF'
 import pytest
 from src.my_service import MyService


 class TestMyService:
     @pytest.fixture
     def service(self):
         return MyService()

     def test_method_returns_expected_for_valid_input(self, service):
         # Arrange
         input_value = "valid"
         # Act
         result = service.method_name(input_value)
         # Assert
         assert result == "expected"

     def test_method_raises_for_invalid_input(self, service):
         # Arrange
         input_value = None
         # Act & Assert
         with pytest.raises(ValueError, match="Invalid input"):
             service.method_name(input_value)
 EOF
 ```

4. Test the skill with examples:
 ```bash
 copilot
 ```
 ```
 Write tests for the user authentication module
 ```

5. Ask specifically about examples:
 ```
 Show me a pytest example for testing the API client
 ```

**Expected Outcome:**
Skill uses example files to generate framework-appropriate tests.
Verify that Copilot actually reads the relevant file in `examples/`; loading only `SKILL.md` does not demonstrate resource use. If necessary, explicitly ask it to use `/test-writer` and read `examples/pytest.py` or `examples/jest.ts`.

### Exercise 3: Create Personal Skills

**Goal:** Create skills that work across all your projects.

> [!NOTE]
> In Exercises 1-2 we created skills under `.github/skills/` — those are **project skills**, scoped to a single repository and shared with your team via Git. In this exercise we use `~/.copilot/skills/` — these are **personal skills**, stored in your home directory and available in every project you open with Copilot CLI. Setting `COPILOT_HOME` relocates that directory. You can also use `~/.agents/skills/` as a personal skill discovery directory (shared with the VS Code extension) unless `COPILOT_HOME` is set. Use project skills for repo-specific tasks; use personal skills for workflows you want everywhere.

**Steps:**

1. Create personal skills directory:
 ```bash
 mkdir -p "${COPILOT_HOME:-$HOME/.copilot}/skills/git-workflow"
 ```

2. Create a Git workflow skill at `~/.copilot/skills/git-workflow/SKILL.md`:

 ~~~markdown
 ---
 name: git-workflow
 description: Manages Git operations following best practices. Use for commits, branches, PRs, and Git troubleshooting.
 ---

 # Git Workflow Assistant

 You help with Git operations following established conventions.

 ## Commit Messages
 Follow Conventional Commits:
 ```
 <type>(<scope>): <description>

 [optional body]

 [optional footer(s)]
 ```

 Types: feat, fix, docs, style, refactor, test, chore

 ## Branching Strategy
 - `main` - Production-ready code
 - `develop` - Integration branch
 - `feature/xxx` - New features
 - `fix/xxx` - Bug fixes
 - `hotfix/xxx` - Urgent production fixes

 ## PR Workflow
 1. Create feature branch from develop
 2. Make atomic commits with clear messages
 3. Push and create PR
 4. Address review feedback
 5. Squash and merge when approved

 ## Common Tasks

 ### Undo last commit (keep changes)
 ```bash
 git reset --soft HEAD~1
 ```

 ### Interactive rebase last N commits
 ```bash
 git rebase -i HEAD~N
 ```

 ### Clean up merged branches
 ```bash
 git branch --merged | grep -v "main\|develop" | xargs git branch -d
 ```
 ~~~

3. Create a code review skill at `~/.copilot/skills/code-review/SKILL.md`:

 ```bash
 mkdir -p "${COPILOT_HOME:-$HOME/.copilot}/skills/code-review"
 ```

 ~~~markdown
 ---
 name: code-review
 description: Performs thorough code reviews focusing on quality, security, and maintainability. Use when reviewing PRs or code changes.
 ---

 # Code Review Expert

 You provide constructive, actionable code review feedback.

 ## Review Checklist
 1. **Correctness** - Does it work as intended?
 2. **Security** - Any vulnerabilities?
 3. **Performance** - Efficient algorithms and queries?
 4. **Maintainability** - Clear and well-structured?
 5. **Testing** - Adequate test coverage?

 ## Feedback Style
 - Be specific and actionable
 - Explain the "why" behind suggestions
 - Distinguish between blocking issues and suggestions
 - Acknowledge good patterns

 ## Categories
 - 🔴 **Blocking** - Must fix before merge
 - 🟡 **Suggestion** - Recommended improvement
 - 🟢 **Nitpick** - Optional style preference
 - 💡 **Question** - Needs clarification

 ## Example Feedback

 🔴 **Blocking**: SQL injection vulnerability
 ```javascript
 // Current (vulnerable)
 db.query(`SELECT * FROM users WHERE id = ${userId}`);

 // Suggested (safe)
 db.query('SELECT * FROM users WHERE id = ?', [userId]);
 ```

 🟡 **Suggestion**: Consider extracting to a helper function for reuse.
 ~~~

4. Test personal skills in any project:
 ```bash
 cd ~/any-project
 copilot
 ```
 ```
 Review the changes in my last commit
 ```

**Expected Outcome:**
Personal skills are available in all projects.

### Exercise 4: Discover and Install Community Skills

**Goal:** Find and use community-created skills.

**Steps:**

1. The [Agent Skills specification](https://agentskills.io/) defines the open standard for skills. Example skills are hosted at [github.com/anthropics/skills](https://github.com/anthropics/skills).

2. Browse the example skills repository:
 ```bash
 # View available skills
 curl -s https://api.github.com/repos/anthropics/skills/contents/skills | jq '.[].name'

 # If you hit the unauthenticated API rate limit, use your gh login instead
 gh api repos/anthropics/skills/contents/skills --jq '.[].name'
 ```

3. Review the license and scripts, then copy the **complete** `mcp-builder` directory into the current project. A URL install materializes only `SKILL.md` and omits its required sibling resources:
 ```bash
 git clone --depth 1 https://github.com/anthropics/skills.git community-skills
 mkdir -p .github/skills
 test ! -e .github/skills/mcp-builder &&
 cp -R community-skills/skills/mcp-builder .github/skills/
 ```

4. Or copy the complete directory to personal skills:
 ```bash
 mkdir -p "${COPILOT_HOME:-$HOME/.copilot}/skills"
 test ! -e "${COPILOT_HOME:-$HOME/.copilot}/skills/mcp-builder" &&
 cp -R community-skills/skills/mcp-builder "${COPILOT_HOME:-$HOME/.copilot}/skills/"
 ```

5. Verify the skill was installed:
 ```bash
 copilot skill list
 ```

6. Test the installed skill:
 ```bash
 copilot
 ```
 ```
 Build a simple MCP server in TypeScript that provides a calculator tool with add, subtract, multiply, and divide operations
 ```

> [!TIP]
> Skills follow the open [Agent Skills](https://agentskills.io/) format. Preserve any required `reference/`, `scripts/`, and license files; single-file URL installation is suitable only for self-contained skills. Example test templates require your own service module and test dependencies.

**Expected Outcome:**
Community skills enhance your Copilot capabilities.

### Exercise 5: Skill with Scripts

**Goal:** Create a skill that includes executable scripts.

**Steps:**

1. Create a deployment skill:
 ```bash
 mkdir -p .github/skills/deploy
 ```

2. Create the skill file at `.github/skills/deploy/SKILL.md` with the following contents:

 ~~~markdown
 ---
 name: deploy
 description: Handles deployment tasks including build, test, and deploy to various environments. Use for deployment operations.
 ---

 # Deployment Assistant

 You demonstrate deployment workflow using dry-run scripts, not a live deployment. Run all commands from `.github/skills/deploy` relative to the repository root.

 ## Environments
 - `development` - Auto-deploy on merge to develop
 - `staging` - Manual trigger, production-like
 - `production` - Manual trigger with approval

 ## Deployment Steps
 1. Run tests: `./scripts/test.sh`
 2. Build: `./scripts/build.sh`
 3. Deploy: `./scripts/deploy.sh staging`

 ## Scripts
 See `scripts/` in this skill directory. First change directory to `.github/skills/deploy`; do not confuse these with repository-root scripts.

 ## Pre-deployment Checklist
 - [ ] All tests passing
 - [ ] No security vulnerabilities
 - [ ] Database changes reviewed
 - [ ] Feature flags configured
 - [ ] Rollback plan documented

 ## Common Commands

 ### Deploy to staging
 ```bash
 ./scripts/deploy.sh staging
 ```

 ### Check deployment status
 ```bash
 ./scripts/status.sh staging
 ```
 ~~~

3. Add helper scripts:
 ```bash
 mkdir -p .github/skills/deploy/scripts

 cat > .github/skills/deploy/scripts/test.sh << 'EOF'
 #!/bin/bash
 set -eu
 echo "DRY RUN: tests would run here; no test suite executed"
 EOF

 cat > .github/skills/deploy/scripts/build.sh << 'EOF'
 #!/bin/bash
 set -eu
 echo "DRY RUN: build would run here; no artifact produced"
 EOF

 cat > .github/skills/deploy/scripts/deploy.sh << 'EOF'
 #!/bin/bash
 ENV=${1:-staging}
 echo "DRY RUN: would deploy to $ENV; no remote changes made"
 EOF

 cat > .github/skills/deploy/scripts/status.sh << 'EOF'
 #!/bin/bash
 ENV=${1:-staging}
 echo "DRY RUN: status for $ENV is unknown; no environment queried"
 EOF

 chmod +x .github/skills/deploy/scripts/*.sh
 ```

4. Test:
 ```bash
 copilot
 ```
 ```
 Using the deploy skill, demonstrate the staging dry run from the skill directory; do not perform a real deployment
 ```

Review the scripts before approving their execution. An unapproved non-interactive `copilot -p` session cannot obtain interactive approval and may deny the shell call; use an interactive approval or narrowly scoped preapproval for these reviewed no-op scripts. Skill loading alone does not grant shell permission.

**Expected Outcome:**
Skill references all four supplied scripts with an explicit working directory. Output demonstrates a dry run, not test/build/deployment success.

### Exercise 6: Understanding Skill Auto-Selection

**Goal:** Observe how Copilot automatically selects skills based on your prompt.

**Steps:**

1. Ensure you have multiple skills from earlier exercises (api-docs, test-writer, deploy).

2. Start Copilot:
 ```bash
 copilot
 ```

3. Ask a question that matches the **test-writer** skill:
 ```
 Write unit tests for a function that validates email addresses
 ```
 Observe: if the skill loads, the output should follow AAA pattern (Arrange, Act, Assert) as defined in the test-writer skill. Check for an actual skill-loading call.

4. Ask a question that matches the **api-docs** skill:
 ```
 Document a REST endpoint POST /users that creates a new user
 ```
 Observe: if the skill loads, the output should follow the OpenAPI/Markdown format from the api-docs skill. A familiar format alone does not prove selection.

5. Ask a question that matches the **deploy** skill:
 ```
 What are the steps to deploy to staging?
 ```
 Observe: the output should reference the deployment checklist and scripts from the deploy skill.

6. Explicitly request a skill by its slash-prefixed name, then verify it loads:
 ```
 Using the /api-docs skill, generate OpenAPI specs for a todo list API
 ```

> [!TIP]
> Copilot decides whether to select a skill using your prompt and the skill's description; automatic selection is not guaranteed. Write clear, specific descriptions, inspect actual skill-loading calls, and request `/test-writer`, `/api-docs`, or `/deploy` explicitly when needed.

**Expected Outcome:**
Observe which prompts actually load skills and which do not. Explicit requests provide a fallback; verify both loading and the resulting output against the skill's guidelines.

## Skill Structure Reference

### Required Files

```
.github/skills/
└── skill-name/
 └── SKILL.md # Required: Skill definition
```

### Optional Files

```
.github/skills/
└── skill-name/
 ├── SKILL.md # Required
 ├── examples/ # Example code
 │ ├── example1.ts
 │ └── example2.py
 ├── templates/ # Code templates
 │ └── template.ts
 └── scripts/ # Helper scripts
 └── helper.sh
```

### SKILL.md Frontmatter

```yaml
---
name: skill-name # Required: lowercase, hyphens, max 64 chars
description: What this skill does and when to use it # Required: max 1024 chars
license: MIT # Optional: License identifier
user-invocable: true # Optional: expose the skill as a slash command
aliases: [alt-name] # Optional: additional slash-command names
allowed-tools: ["view"] # Optional: preapprove listed tools while the skill is active; not a restriction
disable-model-invocation: false # Optional: prevent the model from auto-selecting the skill
---
```

Only `name` and `description` are required. If `name` is omitted, the CLI falls back to the folder name, but always set it explicitly so the skill works across clients. The shipped built-in skills use `user-invocable: false` so they are selected by the model rather than typed as a slash command.

`allowed-tools` grants permission rather than limiting the agent to those tools. Omit shell preapproval unless you have reviewed and trust the skill and all referenced scripts. Client-specific frontmatter support can differ across agents.

### Skill Locations

| Location | Scope | Priority |
|----------|-------|----------|
| `.github/skills/` | Project | Higher |
| `.agents/skills/` | Project | Higher |
| `.claude/skills/` | Project | Higher |
| `~/.copilot/skills/` | Personal | Lower |
| `~/.agents/skills/` | Personal (shared with VS Code); not searched when `COPILOT_HOME` is set | Lower |
| Installed plugins | Plugin | Depends on plugin scope |
| Custom directory added with `copilot skill add <directory>` | Custom | Depends on directory |

## Summary

- ✅ Skills are specialized capabilities that work across AI agents
- ✅ Progressive disclosure loads only relevant content
- ✅ Project skills in `.github/skills/`, personal in `~/.copilot/skills/`
- ✅ Include examples and templates for better output quality
- ✅ Community skills available at [github.com/anthropics/skills](https://github.com/anthropics/skills)
- ✅ Copilot can auto-select skills based on your request; verify loading and use `/skill-name` when needed
- ✅ `copilot skill add` installs skills from files, URLs, or directories
- ✅ `copilot skill list --json` provides machine-readable skill inventory
- ✅ Built-in skills `customize-cloud-agent`, `discover-resources`, `github-pr-media`, and `pr-stack` ship with the CLI and need no configuration
- ✅ Frontmatter supports `user-invocable`, `aliases`, `allowed-tools`, and `disable-model-invocation` beyond `name`/`description`

## Next Steps

→ Continue to [Module 7: Plugins](07-plugins.md)

## References

- [Agent Skills - VS Code Docs](https://code.visualstudio.com/docs/agent-customization/agent-skills)
- [About Agent Skills - GitHub Docs](https://docs.github.com/en/copilot/concepts/customizations/agent-skills)
- [Adding Agent Skills for Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/create-skills)
- [Agent Skills Specification](https://agentskills.io/)
- [Example Skills Repository](https://github.com/anthropics/skills)
