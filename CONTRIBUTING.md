# Contributing

Contributions welcome - improvements to session logic, new template formats, better token estimates, or bug fixes.

## How to Contribute

1. Fork the repo
2. Create a branch: `git checkout -b my-improvement`
3. Make your changes
4. Open a pull request with a clear description of what changed and why

## What is Worth Contributing

- **Better trigger phrases** in SKILL.md frontmatter description - if a prompt should trigger Code-Brain but does not, add it
- **New templates** for stacks not currently covered (mobile, Rust, Go-specific patterns)
- **Improvements to token estimates** in `references/token-guide.md` based on real usage
- **New PATTERNS.md entries** from real project bugs (anonymized) that others might run into
- **Examples** in `examples/` showing what a real `.brain/` folder looks like for different stacks

## What to Avoid

- Do not add features that only apply to one specific project
- Do not remove the hard rules - they exist because violating them causes real problems
- Do not make BRIEF.md longer - the 200-token limit is a hard constraint, not a guideline
- Do not auto-commit in any mode - the user always controls git

## Attribution & Modifications

This skill is by Kishor Gartaula. If you modify and republish this skill:

- Retain the original copyright notice: "Copyright (c) 2026 Kishor Gartaula"
- Credit the original author and link to https://github.com/thisiskishor
- Clearly indicate what you modified
- Include the LICENSE file with your distribution

See [NOTICE.md](NOTICE.md) for full details on attribution requirements.

## License

By contributing, you agree your contributions are licensed under MIT.
