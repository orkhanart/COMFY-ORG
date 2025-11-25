# MCP Servers for AI-Assisted Development

Model Context Protocol (MCP) servers extend Claude Code's capabilities by connecting to external tools, APIs, and services.

## What is MCP?

MCP is Anthropic's open standard for connecting AI models to external tools. Think of it as a universal adapter that lets Claude Code interact with:
- File systems
- Databases
- APIs
- Web browsers
- CI/CD systems

## Essential MCP Servers for Development

### 1. GitHub MCP Server
**Purpose**: Seamless GitHub integration

**Capabilities**:
- Read/create issues
- Manage pull requests
- Trigger CI/CD workflows
- Analyze commits
- Review code

**Setup**:
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "<your-token>"
      }
    }
  }
}
```

**Use Cases**:
```
"Create an issue for the bug we just discussed"
"List open PRs that need review"
"What CI checks failed on the latest commit?"
```

### 2. Sequential Thinking MCP Server
**Purpose**: Structured problem-solving

**Capabilities**:
- Methodical problem decomposition
- Step-by-step reasoning
- Reflective analysis
- Reduces hallucinations

**Why It Matters**:
Instead of jumping to solutions, Claude works through problems systematically, reducing errors.

### 3. Playwright MCP Server
**Purpose**: Web automation and testing

**Capabilities**:
- Browser automation
- E2E test execution
- Screenshot capture
- Accessibility tree analysis

**Use Cases**:
```
"Navigate to localhost:5173 and verify the button works"
"Take a screenshot of the current state"
"Run the E2E tests for the login flow"
```

### 4. File System MCP Server
**Purpose**: Enhanced file operations

**Setup**:
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/project"]
    }
  }
}
```

**Note**: Specify allowed directories for security.

### 5. PostgreSQL/Database MCP Server
**Purpose**: Natural language database queries

**Capabilities**:
- Query databases in plain English
- Schema exploration
- Data analysis

### 6. Docker MCP Toolkit
**Purpose**: Container management

**Capabilities**:
- Build and run containers
- Manage Docker Compose
- Access containerized services

## Configuration

### Claude Code Settings Location
```
~/.claude/settings.json
```

### Example Configuration
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "<token>"
      }
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/Users/you/projects"]
    },
    "playwright": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-playwright"]
    }
  },
  "permissions": {
    "allow": [
      "Bash(git:*)",
      "Bash(pnpm:*)",
      "Bash(npm:*)"
    ],
    "deny": [
      "Bash(rm -rf /)",
      "Read(~/.ssh/*)",
      "Read(~/.aws/*)"
    ]
  }
}
```

## Workflow Automation Examples

### Feature Development Flow
```
1. "Create a GitHub issue for adding dark mode support"
2. "Create a branch for issue #123"
3. [Implement feature]
4. "Run the E2E tests"
5. "Create a PR linking to issue #123"
```

### Bug Investigation Flow
```
1. "Show me the GitHub issue #456"
2. "Search the codebase for related code"
3. "Run the failing test in isolation"
4. [Fix the bug]
5. "Verify the fix with Playwright"
6. "Update the issue with the fix details"
```

### Code Review Flow
```
1. "List PRs waiting for review"
2. "Show me the diff for PR #789"
3. "Check if the CI passed"
4. "Leave a review comment about the type safety issue"
```

## Security Considerations

### Restrict Sensitive Access
```json
{
  "permissions": {
    "deny": [
      "Read(~/.ssh/*)",
      "Read(~/.aws/*)",
      "Read(**/secrets/*)",
      "Read(**/.env*)"
    ]
  }
}
```

### Token Management
- Use environment variables for tokens
- Never commit tokens to version control
- Rotate tokens regularly
- Use minimal required permissions

### Directory Restrictions
Only allow MCP servers access to project directories:
```json
{
  "mcpServers": {
    "filesystem": {
      "args": ["-y", "@modelcontextprotocol/server-filesystem",
               "/Users/you/projects/comfyui-frontend"]
    }
  }
}
```

## Troubleshooting

### MCP Server Not Connecting
1. Check the command path is correct
2. Verify environment variables are set
3. Check server logs for errors
4. Ensure required dependencies are installed

### Permission Denied
1. Review permissions in settings.json
2. Check if operation is in deny list
3. Verify file system permissions

### Slow Performance
1. Limit concurrent MCP operations
2. Use specific file paths instead of wildcards
3. Consider local MCP servers over remote

## Resources

- [Claude Code MCP Documentation](https://docs.claude.com/en/docs/claude-code/mcp)
- [MCP Server Catalog](https://mcpcat.io/)
- [Docker MCP Toolkit](https://www.docker.com/blog/add-mcp-servers-to-claude-code-with-mcp-toolkit/)
- [Composio MCP Guide](https://composio.dev/blog/cluade-code-with-mcp-is-all-you-need)

## ComfyUI Frontend Specific

Recommended MCP setup for this project:
1. **GitHub MCP**: For issue tracking and PR management
2. **Playwright MCP**: For E2E testing the UI
3. **File System MCP**: Limited to project directory

Optional:
- **Storybook MCP**: For component development
- **Figma MCP**: For design-to-code workflows
