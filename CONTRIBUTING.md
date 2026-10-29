# Contributing to Arffornia

Thanks for helping. The full guide lives at
**https://arffornia.github.io/docs/contributing/**; this is the short version.

1. **Find or open an issue.** Anything that changes behaviour starts as an issue.
   `good first issue` and `agent-ready` issues have clear acceptance criteria.
2. **Read the repo's `AGENTS.md`.** It lists the commands, the layout and the rules.
3. **Branch from `main`**: `fix/…`, `feat/…`, `test/…`, `docs/…`, `chore/…`.
4. **Commit** with [Conventional Commits](https://www.conventionalcommits.org/).
5. **Run `make check`**, then open a pull request and fill in the template.

Rules that apply everywhere:

- English in code and docs; anything players read is translated in English **and** French.
- No secrets in git; configuration uses `${CFG_*}` placeholders.
- The Nexus libraries are improved, not replaced.
- Be kind; see the [code of conduct](CODE_OF_CONDUCT.md).
