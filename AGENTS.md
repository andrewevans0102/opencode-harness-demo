# Project Instructions

This project demonstrates how to build an effective AI agent harness using OpenCode with mid-tier models.

## Key Principles

1. **Cost Efficiency**: Use mid-tier models (like Claude Sonnet) instead of frontier models for most tasks
2. **Controlled Workflows**: Enforce structured approaches through specialized agents
3. **Guardrails**: Use deny-by-default read-only agents, require approval for shell and external-directory access, and deny environment-file access
4. **Context Management**: Use compaction and output limits to prevent window exhaustion

## Agent Workflow

When working on tasks, follow this workflow:

1. **Plan First**: Use the planner agent to analyze requirements and create an implementation plan
2. **Implement**: Use the build agent to execute the plan with controlled permissions
3. **Review**: Use the reviewer agent to validate changes before finalizing
4. **Document**: Use the explorer agent to update documentation as needed

## Best Practices

- Always start with a plan before making changes
- Review code before committing
- Keep context windows manageable by breaking work into smaller tasks
- Use the appropriate agent for each task type
- Respect the permission boundaries set for each agent

## Common Commands

```bash
# Start OpenCode
opencode

# Use a specific agent
# In your prompt: "Use the planner agent to..."

# Reload configuration
/reload
```

## Cost Comparison

Using this harness approach with mid-tier models:
- **Planner tasks**: ~80% cheaper than frontier models
- **Review tasks**: ~75% cheaper than frontier models
- **Exploration tasks**: ~85% cheaper than frontier models

Quality remains high when the harness is well-tuned with proper guardrails and clear agent responsibilities.
