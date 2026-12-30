# anti-slop

Public Claude Code plugin (GitHub `TheMizeGuy/anti-slop`, branch `master`). The plugin itself is the `anti-slop/` directory inside this repository.

A new install takes whatever `master` holds, so push only when a change is ready. An existing install is cached by version and changes only after a version bump and `claude plugin update`. Try work in progress with `claude --plugin-dir ./anti-slop` from the repo root.

The maintainer's own setup is in `CLAUDE.local.md`, which is not tracked. If it lies beside this file, read it before a push or a release.

## What ships

- Everything under `anti-slop/` ships: `claude plugin update` copies that directory verbatim to every installer. Maintainer-only material (local paths, private repo names, session or memory-system identifiers, executed work orders, `tools/jev-audit/`) stays at the repo root or outside the repo, and only docs written for a public reader go in `anti-slop/docs/`.
- Before a release, grep the shipped files (`git ls-files -- anti-slop/`) for that material. Use explicit character classes, because `git grep -E` silently ignores `\b`.
- The plugin has no runtime dependencies and no MCP server; add neither.
- Never rename `anti-slop/scripts/slop-scanner.mjs`: the command and the docs point at that path.
- Agent frontmatter carries no model or effort pin.

## Commands

Run these from `anti-slop/scripts`; there is nothing to install, lint or build.

- `npm test` runs the suite. Never run a bare `node --test`: it executes the corpus samples and fails on their deliberate broken imports. Run one file with `node --import ./test/env.mjs --test test/<name>.test.mjs`: the import sets `ANTI_SLOP_PROSE_SCOPE=all`, because the fixtures are prose that the default scope skips.
- `npm run measure` reports precision and recall against the labeled corpus. After a deliberate rule change, regenerate `test/corpus/baseline.json` as `test/corpus/README.md` describes.

## Rules for this repo

- `CONTRIBUTING.md` has the order for changing a rule and the metadata each rule must declare. `confidence-and-evidence.md` is the single definition of the confidence classes, and `CONFIDENCE` in `rules.mjs` must match it.
- These scanner behaviors are deliberate and specified by the tests: the escape hatch (`anti-slop-allow`, `unslop-ignore`), prose noise-stripping, low-confidence words that count only in clusters of two or more, the `suppress` guard on design patterns, `skipInTests`, and the precision guards on hardcoded secrets.
- Design tells run on web extensions only and native tells on Apple extensions only. A web tell that fires on Swift costs more trust than it earns.
- Never widen a rule so far that its fix would remove responsive, accessible or motion-preference behavior; narrow the match instead. `responsive-type-clean.html` and `AdaptiveShell.swift` in the corpus are the controls for this.
- An emoji is what Unicode defines (`EMOJI_ATOM`), never a code-point block list, which flags text glyphs that code uses routinely, above all a plain right arrow. The cost is that emoji newer than the running Node's Unicode tables are missed. Text-presentation pictographs (warning sign, check mark, heart) count as text by decision; to flag some of them again, add a separate tell in the style of `media-control-glyph`.
- The default prose scope stays `user-facing` with no shipped default list, by decision: an unconfigured project scans no prose, and the command and the agent say so instead of calling a skipped README internal. Scope is decided before a file is opened, so that a skipped file cannot abort the run.
- The corpus, measure and dogfood paths pass `{ proseScope: "all" }` explicitly. Never let a project's own policy default leak into a rule measurement.
- Nothing may open an HTTP listener except an explicit `slop-scanner.mjs dashboard` call, and `{"dashboard": false}` in `.anti-slop/config.json` must keep disabling it. Import `dashboard.mjs` and `stats.mjs` dynamically, so that `scan` never loads the HTTP module. The command serves until SIGINT, so the CLI must not reach `process.exit` after it prints the URL, or the port answers nothing. The dashboard shows finding statistics only; the /50 score belongs to `scan`.
- The `slop-detector` agent finds its references through `${CLAUDE_PLUGIN_ROOT}/skills/anti-slop/references`. Never route that lookup through the project directory: it works only in a clone of this repo and reports the library unreachable everywhere else.
- The corpus is the single owner of its fixtures, and ui-craft's `tests/corpus/` is a downstream copy; `anti-slop/docs/rankings-refresh.md` names the owner of each item the three repos share. Never cite a `coverage-boundary` fixture as evidence that its tell is absent: it plants a real tell that the scanner has no rule for.
- `store.mjs` reads `process.cwd()` at import, so a test that needs another project directory must spawn a child Node process. It must also point `ANTI_SLOP_REGISTRY_DIR` at a scratch directory, or it reads and writes the real `~/.anti-slop` registry.
- A synthetic secret in a fixture must not copy a vendor's key format (such as a 24-character `sk_live_` value), because GitHub push protection rejects the push.
- Before committing a Markdown edit, scan it with `node anti-slop/scripts/slop-scanner.mjs scan --prose-scope all <files>` and compare the count with the version before the edit. An edit adds no findings and leaves untouched prose alone. `dogfood.test.mjs` pins the count of every shipped `.md` file.

## Release

1. Bump the version in five places (a test checks that they agree): the `anti-slop/skills/anti-slop/SKILL.md` frontmatter, both `plugin.json` files, `.claude-plugin/marketplace.json` and `anti-slop/scripts/package.json`. Regenerate `package-lock.json` with `npm install --package-lock-only --offline`. Add a CHANGELOG entry.
2. If a rule, a sample or a test was added or removed, correct the counts in the README (the opening and § How it is tested). No test checks them.
3. Create an annotated tag `vX.Y.Z`, then push `master` and the tag.
4. Publish the GitHub release, which a tag alone does not create: `gh release create vX.Y.Z --verify-tag --title vX.Y.Z --notes-file <the CHANGELOG entry> --latest`. Join the wrapped lines of the entry first, because GitHub shows every newline in release notes as a line break.

Refresh the rankings when a new model's default style makes a ranked tell doubtful; `anti-slop/docs/rankings-refresh.md` is the runbook.
