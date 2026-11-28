# Contributing

Thanks for helping skills tell agents what they need. This is a small, focused, read-only tool; contributions that keep it that way are the most welcome.

## The filter

> **A check earns its place only if it tells whether an agent can choose a skill correctly and use it safely.**

Rules that follow from it:

- **GOOD is the specification.** The GOOD rung is the [Agent Skills specification](https://agentskills.io/specification)'s hard rules, the same ones its reference validator (`skills-ref`) checks. Don't add to it or take from it here; propose changes upstream.
- **BETTER and BEST are this project's view**, and say so. A new check states what an agent would get wrong without it.
- **Read-only.** The tool never changes a file. Anything that writes belongs in another tool.
- **Not a linter.** Formatting, auto-fix and security scanning are a linter's job (see the README).
- **Nothing a release offered is taken away.** A new version adds checks; removing one is a discussion first.

## Develop

Requires Node 22 or later.

```bash
npm ci
npm run build        # tsc → dist/
node dist/cli.js .   # run it on the current folder
```

## Test

```bash
npm test             # node --test, test/*.test.ts
npm run typecheck    # tsc --noEmit (strict)
```

CI runs the tests on macOS, Ubuntu and Windows, on Node 22 and 24.

## License

By contributing you agree that your contributions are licensed under the MIT License, the same license that covers this project.
