# OpenCode Harness Demo

A hello-world style project demonstrating how to build an effective AI agent harness with OpenCode using mid-tier models.

## What is This?

This project shows how a well-tuned harness can make mid-tier models just as effective as frontier models for many tasks, while keeping costs low and maintaining reliability. Instead of defaulting to the most expensive model, this configuration uses a combination of guardrails, permissions, and specialized agents to get consistent results.

## Project Structure

```
opencode-harness-demo/
├── README.md                    # This file
├── opencode.jsonc               # OpenCode configuration with harness setup
├── .opencode/
│   └── agents/
│       ├── planner.md           # Planning agent (mid-tier model)
│       ├── reviewer.md          # Review agent (mid-tier model)
│       └── explorer.md          # Exploration agent (cheaper model)
└── AGENTS.md                    # Project-wide instructions
```

## Prerequisites

- [OpenCode](https://opencode.ai/) installed and configured
- API access to a mid-tier model provider (e.g., Anthropic Claude Sonnet, OpenAI GPT-4o)
- Basic understanding of AI agent workflows

## Setup

1. Clone this repository:
   ```bash
   git clone https://github.com/andrewevans0102/opencode-harness-demo.git
   cd opencode-harness-demo
   ```

2. Review the `opencode.jsonc` file to understand the harness configuration

3. Start OpenCode in this directory:
   ```bash
   opencode
   ```

4. Try the example workflows below

## Example Workflows

### Running Agents Independently

#### 1. Planning with Guardrails

Ask OpenCode to plan a feature:

```
Use the planner agent to create an implementation plan for adding user authentication to this project.
```

Or use the custom command:

```
/plan user authentication with JWT tokens
```

The planner agent uses a mid-tier model with strict permissions that prevent it from making changes, only reading and analyzing.

#### 2. Code Review with Cost Control

Ask for a code review:

```
Use the reviewer agent to review the current changes and identify potential issues.
```

Or use the custom command:

```
/review
```

The reviewer uses a mid-tier model focused on analysis rather than expensive frontier models.

#### 3. Exploration with Budget Constraints

Explore the codebase:

```
Use the explorer agent to find all API endpoints and document their purpose.
```

Or use the custom command:

```
/explore API endpoints and their purposes
```

The explorer uses a cheaper model optimized for read-only tasks.

### Automating the Full Workflow

You can also chain agents together for a complete workflow:

```
I need to add user authentication. Please:
1. Use the planner agent to create an implementation plan
2. Implement the plan step by step
3. Use the reviewer agent to review all changes
4. Address any issues and review again
5. Provide a summary
```

This enforces the structured plan-implement-review workflow automatically.

## Key Concepts Demonstrated

### Cost Efficiency

The configuration uses mid-tier models (like Claude Sonnet) instead of frontier models (like Claude Opus) for most tasks. This can reduce costs by 5-10x while maintaining quality through proper harnessing.

### Guardrails and Permissions

Each agent has specific permissions that limit its capabilities:
- Planners, reviewers, and explorers deny all actions by default and allow only read and search operations
- Shell commands and external-directory access require approval for the default build agent
- Environment files cannot be read or edited, except for `.env.example` templates

These permissions reduce risk but are not a substitute for running agents in a trusted, isolated environment.

### Controlled Workflows

The harness enforces a structured approach:
1. Plan first (read-only analysis)
2. Implement (controlled edits)
3. Review (validation before merge)

This prevents the common issues of unbounded tool outputs and context window exhaustion.

## Moving Past This Example

To extend this harness for your own projects:

1. **Add domain-specific agents**: Create agents for testing, documentation, or deployment
2. **Tune permissions**: Adjust based on your team's workflow and security requirements
3. **Experiment with models**: Try different mid-tier models to find the best cost/quality balance
4. **Add skills**: Create reusable skills for common tasks in your codebase
5. **Implement compaction**: Configure context compaction to prevent window exhaustion

## Further Reading

- [OpenCode Documentation](https://opencode.ai/docs/)
- [Blog Post: Mid-Tier Models with a Harness](https://andrewevans.dev/blog/mid-tier-models-harness-alternative-frontier-models/)
- [OpenCode Agents Guide](https://opencode.ai/docs/agents)
- [OpenCode Configuration](https://opencode.ai/docs/config)

## License

Licensed under the [Apache License 2.0](LICENSE).
