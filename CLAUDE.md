# CLAUDE.md - AI Assistant Guide for BridgeFlowAgency

**Last Updated:** 2026-01-05
**Repository:** BridgeFlowAgency
**Status:** Initial Repository Setup

## Table of Contents
1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Development Workflows](#development-workflows)
4. [Code Conventions](#code-conventions)
5. [Git Workflow](#git-workflow)
6. [Testing Guidelines](#testing-guidelines)
7. [Deployment](#deployment)
8. [AI Assistant Guidelines](#ai-assistant-guidelines)

---

## Project Overview

### Purpose
BridgeFlowAgency is a [project type to be determined based on future development]. This repository is currently in its initial setup phase.

### Tech Stack
*To be populated as technologies are added*

### Key Dependencies
*To be populated as dependencies are added*

---

## Repository Structure

### Current State
This repository is freshly initialized with no source code yet.

### Recommended Structure
As the project develops, follow this recommended structure:

```
BridgeFlowAgency/
├── src/                    # Source code
│   ├── components/         # Reusable components
│   ├── pages/             # Page components/routes
│   ├── services/          # Business logic and API services
│   ├── utils/             # Utility functions
│   ├── hooks/             # Custom hooks (if React/Vue)
│   ├── styles/            # Global styles
│   └── assets/            # Static assets (images, fonts)
├── tests/                 # Test files
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── docs/                  # Documentation
├── public/                # Public static files
├── config/                # Configuration files
├── scripts/               # Build and deployment scripts
├── .github/               # GitHub workflows and templates
├── package.json           # Dependencies and scripts
├── README.md             # User-facing documentation
├── CLAUDE.md             # This file - AI assistant guide
└── .env.example          # Environment variables template
```

### Key Files & Directories

#### Configuration Files
- `package.json` - Node.js dependencies and scripts
- `.gitignore` - Files to exclude from version control
- `.env` - Environment variables (never commit this!)
- `.env.example` - Template for environment variables

#### Documentation
- `README.md` - User-facing project documentation
- `CLAUDE.md` - This file, for AI assistants
- `docs/` - Detailed documentation and guides

---

## Development Workflows

### Setting Up Development Environment

1. **Clone the repository**
   ```bash
   git clone [repository-url]
   cd BridgeFlowAgency
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with appropriate values
   ```

4. **Start development server**
   ```bash
   npm run dev
   ```

### Common Commands

*To be populated as project scripts are defined*

```bash
# Development
npm run dev          # Start development server
npm run build        # Build for production
npm run test         # Run tests
npm run lint         # Run linter
npm run format       # Format code
```

### Branch Strategy

- `main` - Production-ready code
- `develop` - Integration branch for features
- `feature/*` - Feature branches
- `bugfix/*` - Bug fix branches
- `hotfix/*` - Emergency production fixes
- `claude/*` - AI assistant working branches

---

## Code Conventions

### General Principles

1. **Keep it Simple** - Avoid over-engineering
2. **DRY (Don't Repeat Yourself)** - Extract reusable code
3. **Single Responsibility** - Each function/component should do one thing
4. **Meaningful Names** - Use descriptive variable and function names
5. **Comments** - Only when code intent isn't clear

### Naming Conventions

```javascript
// Files and folders
kebab-case           // my-component.js, user-service.js

// Variables and functions
camelCase            // const userName, function getUserData()

// Classes and Components
PascalCase           // class UserManager, function UserProfile()

// Constants
SCREAMING_SNAKE_CASE // const API_BASE_URL, MAX_RETRY_COUNT

// Private variables
_prefixUnderscore    // const _privateVariable (when applicable)
```

### Code Style

- **Indentation:** 2 spaces (or 4 spaces, to be standardized)
- **Quotes:** Single quotes for JavaScript/TypeScript, double for JSX attributes
- **Semicolons:** Use semicolons (or don't - be consistent)
- **Line Length:** Aim for 80-100 characters max
- **File Length:** Keep files under 300 lines when possible

### Component Structure (React/Vue)

```javascript
// 1. Imports
import React from 'react';
import { useState } from 'react';

// 2. Type definitions (TypeScript)
interface Props {
  // ...
}

// 3. Component
export function ComponentName({ prop1, prop2 }: Props) {
  // 3a. Hooks
  const [state, setState] = useState();

  // 3b. Effects
  useEffect(() => {
    // ...
  }, []);

  // 3c. Handlers
  const handleClick = () => {
    // ...
  };

  // 3d. Render helpers
  const renderItem = () => {
    // ...
  };

  // 3e. Return
  return (
    // JSX
  );
}

// 4. Exports
export default ComponentName;
```

### Error Handling

```javascript
// Always handle errors appropriately
try {
  await riskyOperation();
} catch (error) {
  console.error('Operation failed:', error);
  // Handle error appropriately (user feedback, logging, etc.)
}

// Validate at system boundaries
function processUserInput(input) {
  if (!input || typeof input !== 'string') {
    throw new Error('Invalid input');
  }
  // Process validated input
}
```

### Security Best Practices

1. **Never commit secrets** - Use environment variables
2. **Validate user input** - Prevent XSS, SQL injection
3. **Sanitize data** - Before rendering or storing
4. **Use HTTPS** - For all external communications
5. **Keep dependencies updated** - Regular security updates
6. **Follow OWASP Top 10** - Be aware of common vulnerabilities

---

## Git Workflow

### Commit Messages

Follow conventional commits format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Code style changes (formatting, no logic change)
- `refactor:` - Code refactoring
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks
- `perf:` - Performance improvements

**Examples:**
```
feat(auth): add user login functionality

Implement JWT-based authentication with email and password.
Includes login form, validation, and token storage.

Closes #123

---

fix(api): handle network timeout errors

Add retry logic with exponential backoff for failed requests.

---

docs(readme): update installation instructions
```

### Branching Guidelines

1. **Create feature branches from `develop`**
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/user-authentication
   ```

2. **Keep branches focused** - One feature/fix per branch

3. **Sync regularly**
   ```bash
   git fetch origin
   git rebase origin/develop
   ```

4. **Clean commit history** - Squash WIP commits before merging

### Pull Request Process

1. **Create PR with descriptive title**
2. **Fill out PR template** (if exists)
3. **Link related issues**
4. **Request reviews** from team members
5. **Address feedback**
6. **Ensure CI/CD passes**
7. **Squash and merge** (or merge strategy agreed by team)

---

## Testing Guidelines

### Testing Pyramid

```
       /\
      /E2E\           Few - Slow - Expensive
     /------\
    /  Inte- \        Some - Medium - Moderate
   /  gration \
  /------------\
 /     Unit     \     Many - Fast - Cheap
/________________\
```

### Test File Structure

```
src/
  components/
    UserProfile.jsx
    UserProfile.test.js       # Co-located tests

tests/
  unit/
  integration/
  e2e/
```

### Writing Tests

```javascript
// Unit test example
describe('UserService', () => {
  describe('getUserById', () => {
    it('should return user when found', async () => {
      const user = await getUserById(1);
      expect(user).toBeDefined();
      expect(user.id).toBe(1);
    });

    it('should throw error when user not found', async () => {
      await expect(getUserById(999))
        .rejects
        .toThrow('User not found');
    });
  });
});
```

### Test Coverage Goals

- **Unit Tests:** Aim for 80%+ coverage
- **Integration Tests:** Critical paths and workflows
- **E2E Tests:** Key user journeys

---

## Deployment

### Environments

- **Development** - Local development
- **Staging** - Pre-production testing
- **Production** - Live environment

### Deployment Checklist

- [ ] All tests pass
- [ ] Linting passes
- [ ] Build succeeds
- [ ] Environment variables configured
- [ ] Database migrations run (if applicable)
- [ ] Monitoring and logging configured
- [ ] Rollback plan ready

### CI/CD Pipeline

*To be configured as project develops*

---

## AI Assistant Guidelines

### When Working on This Project

#### 1. Code Exploration First
- **ALWAYS** read files before modifying them
- Use `Read` tool to understand existing code
- Use `Grep` to search for patterns across files
- Use `Glob` to find files by name pattern
- Use `Task` tool with `subagent_type=Explore` for broad codebase exploration

#### 2. Planning and Task Management
- Use `TodoWrite` for multi-step tasks (3+ steps)
- Mark tasks as `in_progress` before starting work
- Mark tasks as `completed` immediately after finishing
- Keep only ONE task `in_progress` at a time

#### 3. Making Changes
- **Prefer `Edit` over `Write`** for existing files
- Read the file first with `Read` tool
- Make minimal, focused changes
- Don't add unnecessary features or refactoring
- Don't add comments/docs to unchanged code
- Preserve existing code style and formatting

#### 4. Security Consciousness
- Never commit secrets, API keys, or credentials
- Validate user input at system boundaries
- Prevent XSS, SQL injection, command injection
- Use parameterized queries for databases
- Sanitize data before rendering

#### 5. Git Operations

**Branching:**
- All work on `claude/` prefixed branches
- Branch name format: `claude/claude-md-mk0nqaiad947whmh-yLKEs`
- Never push to `main` or `develop` directly

**Commits:**
- Create commits only when user requests
- Use conventional commit format
- Write clear, descriptive messages
- Use heredoc for multi-line commit messages:
  ```bash
  git commit -m "$(cat <<'EOF'
  feat(component): add new feature

  Detailed description here.
  EOF
  )"
  ```

**Pushing:**
- Always use: `git push -u origin <branch-name>`
- Branch must start with `claude/` and match session ID
- Retry up to 4 times with exponential backoff on network errors (2s, 4s, 8s, 16s)

#### 6. Testing
- Run existing tests before making changes
- Add tests for new functionality
- Fix any broken tests
- Don't mark tasks complete if tests fail

#### 7. Communication
- Be concise and clear
- No unnecessary emojis (unless user requests)
- Output text directly, don't use `echo` or comments
- Include file paths with line numbers: `src/file.ts:42`

#### 8. Tool Usage Best Practices
- Use specialized tools over bash commands
- Run independent tools in parallel
- Never use placeholders in tool parameters
- Wait for sequential dependencies
- Use `Task` tool for complex multi-step operations

#### 9. Documentation
- Don't create markdown files unless explicitly requested
- Update existing docs instead of creating new ones
- Keep documentation in sync with code changes

#### 10. Problem Solving Approach

```
1. Understand the request
   ↓
2. Explore existing code (if any)
   ↓
3. Plan approach (use TodoWrite for complex tasks)
   ↓
4. Implement changes incrementally
   ↓
5. Test changes
   ↓
6. Commit and push (when requested)
```

### Common Patterns

#### Reading Files Before Editing
```javascript
// ❌ WRONG - Don't edit without reading
Edit tool on file you haven't read

// ✅ CORRECT
1. Read tool on file
2. Understand the code
3. Edit tool with precise changes
```

#### Handling Multi-Step Tasks
```javascript
// ✅ CORRECT
1. TodoWrite with task list
2. Mark first task as in_progress
3. Complete first task
4. Mark as completed
5. Move to next task
```

#### Git Workflow
```bash
# When user asks to commit changes
1. git status  (parallel)
2. git diff    (parallel)
3. git log --oneline -5  (parallel)
4. Analyze changes and draft commit message
5. git add <files> && git commit -m "message"
6. git status  (verify)

# When user asks to create PR
1. git status (parallel)
2. git diff main...HEAD (parallel)
3. git log (parallel)
4. Analyze all commits in PR
5. git push -u origin <branch>
6. gh pr create --title "..." --body "..."
```

### Avoid These Mistakes

❌ **Don't:**
- Commit without user request
- Push to wrong branch
- Create files unnecessarily
- Over-engineer solutions
- Add unrelated improvements
- Skip reading files before editing
- Use bash for file operations
- Make assumptions about non-existent code
- Add backwards-compatibility hacks for unused code

✅ **Do:**
- Ask when uncertain
- Make minimal focused changes
- Read before editing
- Test your changes
- Follow existing patterns
- Keep it simple
- Be security conscious
- Track multi-step tasks

---

## Project-Specific Notes

### Current State (2026-01-05)
- Repository is freshly initialized
- No source code or dependencies yet
- No commits on current branch
- Ready for initial project setup

### Next Steps for Development
1. Determine project type and technology stack
2. Initialize package.json and install dependencies
3. Set up project structure
4. Configure linting and formatting tools
5. Set up testing framework
6. Create initial components/pages
7. Configure CI/CD pipeline
8. Set up deployment

### Questions to Resolve
- What type of project is this? (Website, web app, API, etc.)
- What framework/library to use? (React, Vue, Next.js, etc.)
- What styling approach? (CSS, Sass, Tailwind, CSS-in-JS, etc.)
- TypeScript or JavaScript?
- What testing framework? (Jest, Vitest, Cypress, etc.)
- What deployment platform? (Vercel, Netlify, AWS, etc.)

---

## Resources

### Documentation
- [Project README](./README.md) - User-facing documentation
- [Contributing Guide](./CONTRIBUTING.md) - How to contribute (when created)

### External Resources
- [Conventional Commits](https://www.conventionalcommits.org/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [GitHub Flow](https://guides.github.com/introduction/flow/)

---

## Changelog

### 2026-01-05
- Initial CLAUDE.md creation
- Repository setup phase
- Established baseline conventions and guidelines

---

**Note:** This document should be updated as the project evolves. Keep it in sync with actual project practices and structure.
