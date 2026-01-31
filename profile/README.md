# Decision Graph

**Document the Why.**

Every company has a General Ledger for money. Few have one for decisions.

Decision Graph (`dg`) is a CLI tool that creates a knowledge graph of decisions, architecture, processes, and operational knowledge. Git-versioned and designed for both humans and AI agents.

## Why?

- **Corporate amnesia is real** — Decision rationale gets lost in email, chat, and meeting notes
- **"Why did we do this?"** — The question that haunts every codebase and organization
- **Make the implicit explicit** — Capture decisions when they happen, challenge them when you learn more

## Get Started

```bash
# Install via Homebrew
brew install decisiongraph/tap/dg

# Or with Nix flake
nix flake init -t github:decisiongraph/dg
devenv shell

# Initialize in your project
dg init

# Create your first decision
dg new decision "Use PostgreSQL for persistence"
```

## Links

- [Documentation](https://github.com/decisiongraph/dg#readme)
- [Installation](https://github.com/decisiongraph/dg#installation)
