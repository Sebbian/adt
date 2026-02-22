# ADT - Autonomous Discovery Testing

> **Discover the unknown. Verify the known. Evolve the baseline.**

## What is ADT?

ADT is an autonomous testing framework that discovers what we don't know while verifying what we do know. It independently explores systems, identifies behaviors, and evolves its understanding over time.

**Autonomous by nature, cooperative by design** — The system independently explores and discovers, becoming a cooperative partner that enables users to guide and nurture where needed.

## Documentation

- **[VISION.md](VISION.md)** — Project vision, architecture, and core concepts
- **[STRATEGY.md](STRATEGY.md)** — Strategic roadmap and implementation phases
- **[DISCOVERY_APPROACH.md](DISCOVERY_APPROACH.md)** — Discovery methodology, BDD generation, UX analysis, and baseline management
- **[CONFIGURATION.md](CONFIGURATION.md)** — Configuration options, CLI commands, and examples

## Cline Rules

This project uses shared `.clinerules` from the workspace root. These rules guide AI-assisted development and are ignored by git to maintain consistency across projects.

**If you modify the rules and want to keep your changes:**
```bash
git stash  # Save local changes
git stash pop  # Restore after pull
```

**To contribute improvements:**
1. Create a PR on the [clinerules repo](../clinerules/)
2. Follow the guidelines in [writing-effective-clinerules.md](../.clinerules/writing-effective-clinerules.md)

## License

MIT