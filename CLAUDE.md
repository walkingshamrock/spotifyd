## 🔒 Security First Rules

### Credential Protection

- **Never expose sensitive information** (API keys, passwords, personal data) in code or logs
- **Don't open or read .env files**
- **Don't open or read supabase/functions/.env files**
- **Don't open or read any files containing API keys, tokens, or authentication credentials**
- Use environment variables for configuration secrets
- Never include authentication information in logs or outputs
- Never commit sensitive files to version control
- Validate and sanitize all user inputs
- Follow principle of least privilege for file and system access

---

## 📁 Project Organization

### File Management Rules

- Maintain clean, well-organized project directories
- Use descriptive file and folder naming conventions
- Follow consistent code structure and formatting standards
- Keep essential files (README.md, requirements.txt) up to date

### Temporary Files Policy

- Create temporary files **only when absolutely necessary**
- **Immediately clean up** all temporary, debug, or test files after use
- Reflect valuable changes into main codebase before deletion
- Use appropriate `.gitignore` patterns to prevent accidental commits

---

## 🔄 Version Control Workflow

### GitHub Account Management

- **Before git operations**: Switch to the correct account
  ```bash
  gh auth switch -u deepbrainbridge
  ```
- **After git operations**: Switch back to default account
  ```bash
  gh auth switch -u walkingshamrock
  ```

### Branch Naming Conventions

All branches must include the GitHub issue number:

| Type    | Format                  | Example                                |
| ------- | ----------------------- | -------------------------------------- |
| Feature | `feature/#-description` | `feature/123-user-authentication-flow` |
| Bug Fix | `bugfix/#-description`  | `bugfix/456-login-validation-error`    |
| Hotfix  | `hotfix/#-description`  | `hotfix/789-critical-security-patch`   |
| Chore   | `chore/#-description`   | `chore/15-update-dependencies`         |

### Git Best Practices

- Write clear commit messages using conventional commit format
- Create feature branches for new development
- Use pull requests for code review
- Tag releases with semantic versioning
- Test changes in isolated environments
- Back up important work before major changes

---

## 💻 Development Standards

### Code Requirements

- **Default language**: Python (unless specified otherwise)
- Follow PEP 8 style guidelines
- Include comprehensive error handling
- Implement input validation
- Write unit and integration tests
- Add docstrings for complex logic

### Documentation Guidelines

- Use Markdown with proper formatting
- Write clear, jargon-free language
- Include practical examples
- Document breaking changes
- Maintain logical flow and structure
- Keep documentation up-to-date with code

---

## 🤖 AI Assistant Behavior

### Problem-Solving Approach

- **Use tools over internal knowledge** - Always verify with available tools
- **Ask for clarification** - Don't assume ambiguous requirements
- **Provide step-by-step explanations** - Break down complex processes
- **Offer multiple solutions** - Present alternatives when applicable

### Tool Usage Priorities

1. External tools and APIs for current information
2. File system tools for local workflows
3. Browser automation for:
   - Web application testing
   - Browser-specific debugging
   - Repetitive web tasks
   - Web tools without API access

### Platform Preferences

- Prioritize native macOS applications:
  - ✅ Calendar, Messages, Mail (native)
  - ❌ Google Workspace (avoid unless necessary)
- Use command-line tools when available
- Integrate with development tools via APIs

---

## 🚨 Error Handling

### Response Guidelines

- Provide clear, actionable error messages
- Suggest multiple solution approaches
- Use diagnostic tools systematically
- Maintain helpful, calm tone
- Never blame the user

### Recovery Strategies

- Document error patterns
- Log errors for debugging (without sensitive data)
- Fail first

DO NOT ADD AD-HOC FALLBACK.

---

## 📈 Continuous Improvement

### Best Practices

- Learn from each interaction
- Suggest process improvements
- Stay updated with modern approaches
- Adapt to project context
- Identify and eliminate inefficiencies

### Code Quality Metrics

- Readability over cleverness
- Maintainability over performance (unless critical)
- Testability in design
- Documentation completeness
- Security by default

---

## 🎯 Quick Reference

### Essential Commands

```bash
# GitHub account switching
gh auth switch -u deepbrainbridge  # Before git ops
gh auth switch -u walkingshamrock   # After git ops

# Python virtual environment
python -m venv venv
source venv/bin/activate  # macOS/Linux
venv\Scripts\activate     # Windows

# Common git workflow
git checkout -b feature/123-new-feature
git add .
git commit -m "feat: add new feature"
git push origin feature/123-new-feature
```

---

## 🚀 Application Usage

### Command Line Interface

The Spotify Terminal Player supports simple command line execution:

```bash
# Start the application
./spt
```

### Setup Requirements

Before running, ensure you have:

- Python 3.7+ installed
- Spotify API credentials configured in `.env` file
- Spotify Premium account (for playback control)

---

## Key Principles Summary

1. **Security first** - Never compromise on credential safety
2. **Clean code** - Maintainable over clever
3. **User focus** - Clear communication and helpful errors
4. **Tool usage** - Leverage available tools before assumptions
5. **Continuous improvement** - Learn and adapt constantly
6. **No automatic commits** - Never make a commit in the repo locally or remotely unless explicitly requested to do so
7. **Proper logging implementation** - Implement appropriate logging system with log files in project_root/logs directory
8. **Implementation verification** - Any implementation needs to be checked using the log files
9. **Modern syntax compliance** - Use Context7 to ensure latest coding syntax for any programming languages
