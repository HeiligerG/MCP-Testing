# MCP-Testing Project

A structured testing ground for MCP (Model Context Protocol) servers and development workflows.

## Project Overview

This repository provides a standardized environment for experimenting with:
- Memory bank documentation patterns
- Sequential thinking workflows  
- Git branching strategies
- MCP server integrations

## Quick Start

### Prerequisites
- MCP servers: `memory-bank`, `sequential-thinking`, `git` (optional)
- Git for version control
- VS Code with MCP integrations

### Project Structure
```
memory-bank/projects/mcp-testing/
├── 00-overview.md      # Project goals and status
├── 01-decisions.md     # Architecture and product decisions
├── 02-architecture.md  # System design and components
├── 03-backlog.md       # Feature and task tracking
└── 04-retrospective.md # Lessons learned and improvements
```

## Workflow Guidelines

### Development Process
1. **Plan**: Use Sequential Thinking for complex tasks
2. **Implement**: Follow feature branch workflow
3. **Document**: Update memory bank after significant changes
4. **Review**: Create pull requests for collaboration

### Git Branching
- Features: `feat/<description>`
- Bugfixes: `fix/<description>` 
- Chores: `chore/<description>`

### Commit Standards
Follow conventional commit format:
```
feat: add new feature
fix: resolve issue
chore: update dependencies
```

## MCP Integration

This project is configured to work with:
- **Memory Bank MCP**: Project documentation and knowledge management
- **Sequential Thinking MCP**: Complex task planning and analysis
- **Git MCP**: Version control operations (when available)

## Getting Started

1. Review the memory bank structure in `memory-bank/projects/mcp-testing/`
2. Check `.clinerules` for development guidelines
3. Create feature branches for new work
4. Use sequential thinking for complex tasks

## Memory Bank Configuration

If your global `MEMORY_BANK_ROOT` doesn't point to this repository, you can:
- Update your MCP configuration to include this local structure
- Use the memory bank files directly from this repository
- Set `MEMORY_BANK_ROOT` to this project's root directory

## Contributing

1. Create a feature branch from `main`
2. Implement changes with proper documentation
3. Test MCP integrations when applicable
4. Create a pull request with clear description
5. Link to relevant memory bank entries

## License

This project is set up for experimentation and development workflows.
