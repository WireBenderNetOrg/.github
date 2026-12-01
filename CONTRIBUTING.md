# Contributing to WireBender

Thank you for looking. WireBender is a small project, so the most useful things are, in order:
a clear bug report, a board that shows the problem, and then code.

## Report a bug or suggest something

[Open an issue](https://github.com/WireBenderNetOrg/wire-bender/issues/new/choose). For a bug,
attach the board if you can (in the board list, the board's menu → Board file gives a `.wirebender.json` file) and
say what you expected. A security problem goes to the address in the
[security policy](https://github.com/WireBenderNetOrg/wire-bender/blob/main/SECURITY.md), not
to a public issue.

## Change the code

1. Read the README's "Run it" section and get `pnpm dev` running (Node 24, pnpm).
2. For anything that changes behaviour, read the designs first: `docs/superpowers/specs/`. A
   change that goes against one needs the design changed with it, so open an issue to talk
   about it before writing much code.
3. Keep to the project's rules (`CLAUDE.md` has the short form):
   - `core/` is pure TypeScript: no Vue, Nuxt, Node `fs` or DOM. The app and the CLI call the
     same `core/` functions.
   - The check is advisory only. Nothing may say a board is safe to power, and findings end
     with: "Advisory only. Check the board with a meter before powering it."
   - `reference/` is read-only.
4. Before you open a pull request: `pnpm test`, `pnpm typecheck` and `pnpm lint` pass, and new
   behaviour has tests.

Small pull requests that do one thing are the ones that get merged.

## Licence

WireBender is Apache 2.0. By contributing you agree that your contribution is under the same
licence.
