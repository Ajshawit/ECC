# Performance Optimization

## Model Selection Strategy

**Haiku 4.5** (cheapest tier, ~3x cost savings over Sonnet):
- Lightweight agents with frequent invocation
- Trivial mechanical sweeps and transforms
- High-fan-out worker agents in multi-agent systems

**Sonnet 4.6** (strong, cost-efficient coding model):
- Bounded, well-specified implementation tasks
- Parallel worker agents executing a tight blueprint
- Narrow-lens review passes

**Fable 5 / Opus 4.8** (deepest reasoning, best coding):
- Main development work and planning
- Orchestrating multi-agent workflows
- Complex architectural decisions
- Verification and review gates
- Anything touching subtle domain logic

## Context Window Management

Avoid last 20% of context window for:
- Large-scale refactoring
- Feature implementation spanning multiple files
- Debugging complex interactions

Lower context sensitivity tasks:
- Single-file edits
- Independent utility creation
- Documentation updates
- Simple bug fixes

## Extended Thinking + Plan Mode

Extended thinking is enabled by default, reserving up to 31,999 tokens for internal reasoning.

Control extended thinking via:
- **Toggle**: Option+T (macOS) / Alt+T (Windows/Linux)
- **Config**: Set `alwaysThinkingEnabled` in `~/.claude/settings.json`
- **Budget cap**: `export MAX_THINKING_TOKENS=10000` (bash) or `$env:MAX_THINKING_TOKENS = "10000"` (PowerShell)
- **Verbose mode**: Ctrl+O to see thinking output

For complex tasks requiring deep reasoning:
1. Ensure extended thinking is enabled (on by default)
2. Enable **Plan Mode** for structured approach
3. Use multiple critique rounds for thorough analysis
4. Use split role sub-agents for diverse perspectives

## Build Troubleshooting

If build fails:
1. Use **build-error-resolver** agent
2. Analyze error messages
3. Fix incrementally
4. Verify after each fix
