# anti-slop

Finds what AI tools leave behind in code, web pages and prose: the empty `catch`, the image without alt text, the purple gradient nobody chose, the "it's not just X, it's Y".

It is a Claude Code plugin with three parts. A scanner checks files against 102 fixed rules. An agent reads for what no rule can see. A skill holds Claude to the same rules while it writes copy or builds UI. The scanner also runs without Claude Code, in a terminal or a CI job: plain Node, nothing to install, no model, no network.

It is for people who let an agent write code, interfaces or public text and want the usual slips named before somebody else finds them. It reports each one with its line and a fix, and changes your files only when you ask. It is not an AI detector: people make the same slips, and a report never says who wrote a file.

## Install

```bash
claude plugin marketplace add TheMizeGuy/anti-slop
claude plugin install anti-slop@anti-slop
```

Start a new session and type `/slop-check path/to/file.tsx`. In a session that is already open, type `/plugin` in place of `claude plugin` in both lines, then `/reload-plugins`.

Without Claude Code, all it takes is a clone and Node 22 or newer:

```bash
git clone https://github.com/TheMizeGuy/anti-slop
node anti-slop/anti-slop/scripts/slop-scanner.mjs scan path/to/file.tsx
```

## What a scan prints

One of the samples in this repository is a [33-line React component](anti-slop/scripts/test/corpus/code/render-user-card.tsx). Inside the clone, this command scans it. Shown are three of the five findings, with long lines wrapped:

```text
$ node anti-slop/scripts/slop-scanner.mjs scan \
    anti-slop/scripts/test/corpus/code/render-user-card.tsx
anti-slop/scripts/test/corpus/code/render-user-card.tsx
Scan score: 37/50 | SOME | 5 violation(s)

[HIGH] dangerouslySetInnerHTML (XSS risk) (1x)  (dangerous-inner-html, line 27, Hard defect)
  fix: Prefer JSX children or `textContent`; where HTML is truly needed, sanitise on the way
       in (`DOMPurify.sanitize`).
[MEDIUM] Interpolated Tailwind class (never reaches the stylesheet) (1x)
         (tailwind-dynamic-class, line 25, Hard defect)
  fix: Write the complete class names and pick between them with a lookup map, so Tailwind's
       build-time scan can see each one.
...
[MEDIUM] async callback passed to forEach (the promises are dropped) (1x)
         (async-foreach, line 12, Hard defect)
  fix: Use `await Promise.all(items.map(save))` for parallel work, or a `for...of` loop with
       `await` where order or back-pressure matters.
...
```

Each finding names the rule, the line, how sure the scanner is (from `Hard defect` down to `Taste note`) and what to write instead. The command then exits with 1, which is what stops a CI job. One file takes about a tenth of a second.

## How it is tested

- **102 rules**: 53 for web pages, 8 for Apple platforms, 28 for code, 15 for prose (two rules count in two groups, so the four numbers add up to 104). Beside them it looks for 55 words and 40 phrases and counts em dashes and emoji. All are in [`rules.mjs`](anti-slop/scripts/lib/rules.mjs).
- **105 labeled samples**: 58 with 141 planted faults, 44 clean ones that must stay silent, and 3 with a fault that no rule covers. They are in [`test/corpus`](anti-slop/scripts/test/corpus).
- **140 of the 141 faults found, no false alarm.** This is the [committed result](anti-slop/scripts/test/corpus/baseline.json). The miss is a React effect that sets state a few lines further down, because that rule reads one line at a time.
- **498 tests**, with nothing to install: inside the clone, run `cd anti-slop/scripts && npm test`. They fail as soon as a rule misses a fault it used to find or raises a new false alarm. In the same folder, `npm run measure` prints the result above.

Most of the samples were written for these rules. The numbers show that the rules do what they say, not how much they catch in your code. Another project's samples are the harder test: of the 450 faults that [impeccable](https://github.com/pbakaus/impeccable) labels in its own test pages, anti-slop 2.5.0 found 213 ([changelog](CHANGELOG.md#250---2026-10-26)). The agent has not been measured this way.

## What it checks

| | The scanner flags | The agent reads for |
|---|---|---|
| Code | Hardcoded credentials, `eval`, `innerHTML`, `shell=True`, `pickle` and `yaml.load`, swallowed errors, unfinished stubs, `as any`, `async` inside `forEach` | SQL injection, path traversal, N+1 queries, missing timeouts, race conditions, money in floating point, needless layers |
| Web pages | Low contrast, missing alt text, removed focus outlines, blocked zoom, skipped headings, type under 12px, buttons that do nothing, purple gradients, untouched shadcn, Tailwind and Bootstrap defaults | Missing empty, error and loading states, a layout that would fit any product |
| SwiftUI and UIKit | Fixed frames and font sizes, `UIScreen.main.bounds`, branching on the device type | Layout that wastes the window or breaks in another one |
| Prose | Words and phrases that AI overuses, "not just X, it's Y", too many em dashes, emoji, leftover assistant text | Monotonous sentence rhythm, flattery, paragraphs that say nothing |
| Changes to existing code | No rule | Tests weakened until they pass, silent changes of behavior, deleted code that was in use |

**A clean scan is a floor, not a review.** The scanner sees only what a pattern in one file can decide. It has no rule for SQL injection, path traversal, N+1 queries, missing timeouts or race conditions, and it does not resolve Tailwind colors or stylesheets in other files. Neither part sees an invented API; your build or type check does. The [coverage matrix](anti-slop/skills/anti-slop/references/empirical-rankings.md#coverage-matrix) lists what each part can reach.

Rules yield to the subject. Academic writing keeps its hedging, legal writing keeps "ensure" and "comprehensive", ML code keeps "converge". If a listed word is the precise term for what you mean, use it.

## Use it in Claude Code

```
/slop-check                              # Claude's last answer
/slop-check src/components/Header.tsx    # one file
/slop-check src/components/              # a folder, up to 50 files
/slop-check diff                         # everything not committed yet, new files included
/slop-check pr                           # the pull request of this branch
```

`/slop-check` runs the scanner, sends the `slop-detector` agent to read the same files, and shows both reports. It fixes nothing until you ask. Claude's last answer is not a file, so there the agent works alone.

The two scores measure different things. `Scan score: N/50` starts at 50 and loses 5, 2 or 1 points per finding, by severity. `Review score: N/M` is the agent's judgment on directness, specificity, authenticity, economy and soundness, ten points each; what it could not assess is left out of the total.

The `anti-slop` skill needs no command. Claude loads it when it writes UI copy, release notes or public docs, when it builds UI, and when you ask whether something reads as AI-written.

The plugin has no hooks and no MCP server. It adds a few hundred tokens to every session; `claude plugin details anti-slop` shows the estimate. A scan calls no model. A review does, and the agent first reads at least 7,000 words of the 13 [reference files](anti-slop/skills/anti-slop/references), and more for each kind of content under review.

## Use it in CI

Run this in your project's root. It puts a clone beside the project, scans the files the branch changed, and fails on findings of high severity:

```bash
git clone --depth 1 https://github.com/TheMizeGuy/anti-slop ../anti-slop
git diff --name-only -z --diff-filter=d origin/main... |
  xargs -0 -r node ../anti-slop/anti-slop/scripts/slop-scanner.mjs scan --fail-on high
```

`--diff-filter=d` leaves out deleted files, which would stop the scan. Add `--branch` and a release tag to the clone to pin a version. The general form is `slop-scanner.mjs scan [options] <file...>`, with these options:

- `--format text|json`: output format, `text` by default.
- `--fail-on any|high|medium|low|none`: the lowest severity that makes the exit code nonzero, `any` by default. `medium` keeps the mildest findings in the report without failing the build.
- `--prose-scope user-facing|all`: whether prose files are scanned; see [Configuration](#configuration).
- `--record`: writes the findings to `.anti-slop/` in your project for `history`, `stats` and `dashboard`. Without it a scan writes nothing.
- `--quiet`: prints nothing, exit code only. If prose scope skipped every file given, one line on stderr still says so.
- `-h`, `--help`: the full option list.

Exit codes: `0` nothing at or above the threshold, `1` findings, `2` a usage error or a file it cannot read. It takes files only, no folders and no globs, so pass it a list as above.

The report goes to stdout. Notes on what a static scan of a file type cannot see go to stderr, or into the `coverage` array with `--format json`.

### Exceptions

A line with `anti-slop-allow: <reason>` (or `unslop-ignore`) is exempt from every rule. The marker goes on the line of the finding, in whatever comment syntax the file uses:

```js
const DEMO_API_KEY = "demo-key-2026"; // anti-slop-allow: fixture for the auth test
```

To waive one rule and keep the others reading the line, name it before ` -- ` and the reason:

```css
.wordmark { background-clip: text; } /* anti-slop-allow: gradient-text -- our own wordmark */
```

Every id before the ` -- ` must be a real rule id. A waiver with an unknown one suppresses nothing, and a note on stderr names it. The prose rules treat any marker as exempting the whole line. The scanner accepts a marker without a reason; write one anyway, for whoever has to decide later whether it still holds. `slop-scanner.mjs stats` counts what was suppressed, so a gate that is slowly being argued away still shows.

### Configuration

Put a `.anti-slop/config.json` in your project:

```json
{
  "allowedWords": ["leverage", "ecosystem"],
  "proseScope": "user-facing",
  "userFacingProse": ["docs/release-notes/**", "README.md"],
  "dashboard": false
}
```

- `allowedWords`: words from the list that are fine in this project. It does not cover phrases.
- `proseScope`: whether prose files (`.md`, `.mdx`, `.txt`, `.rst`) are scanned. The writing rules are meant for text that readers outside the project see, and most Markdown in a repository is not that. So `user-facing`, the default, scans only the files listed in `userFacingProse` and prints the rest as `skipped (prose scope: user-facing)`, never as clean; a skipped file does not change the exit code. `all` scans every prose file. The `--prose-scope` option outranks the `ANTI_SLOP_PROSE_SCOPE` variable, which outranks this key. Code files are scanned either way.
- `userFacingProse`: globs relative to the folder the scanner runs in, which is also where it looks for this file, so run it from the project root. They ignore case. `**` crosses folders, `*` and `?` stay within one: `docs/release-notes/**` takes a folder, `**/*.md` every Markdown file, `README.md` only the one in the root.
- `dashboard`: `false` switches the dashboard off.

### Dashboard

`slop-scanner.mjs dashboard`, run from your project's root, serves a local page with the findings recorded there: scans, severities, findings by rule and over time. It is the only command that opens a port. It starts only when you run it and stops with Ctrl-C. Each project gets a port of its own, and the page has a tab for every project whose dashboard is running; that list is in `~/.anti-slop/registry.json`, or where `ANTI_SLOP_REGISTRY_DIR` points.

## Where the rules come from

Where counts exist, they decide how much a tell weighs. They come from three studies of public Reddit posts, [vibecoded-design-tells](https://github.com/JCarterJohnson/vibecoded-design-tells), which measured what people name when they call a text, a program or a page AI-made. [`empirical-rankings.md`](anti-slop/skills/anti-slop/references/empirical-rankings.md) has the tables, and also the popular tells that the data does not support, such as bento grids. The contrast rules compute WCAG 1.4.3. Many of the other design rules restate checks from impeccable.

Why bother, in other people's numbers:

- In 470 open-source pull requests, those written with AI had 10.83 issues each, those by humans alone 6.45 ([CodeRabbit, 2025](https://www.coderabbit.ai/blog/state-of-ai-vs-human-code-generation-report)).
- A test of about 1,400 public vibe-coded apps found 34,232 vulnerabilities, more than 400 exposed secrets and 175 exposures of personal data ([Escape, 2025](https://escape.tech/state-of-security-of-vibe-coded-apps)).
- Refactoring fell from 25% of changed lines in 2021 to less than 10% in 2024 ([GitClear, 2025](https://www.gitclear.com/ai_assistant_code_quality_2025_research)).
- "I'd like to formally apologize for making every button in Tailwind UI `bg-indigo-500` five years ago, leading to every AI generated UI on earth also being indigo." ([Adam Wathan](https://x.com/adamwathan/status/1953510802159219096), who created Tailwind CSS)

## Limits

It is tuned for Python, TypeScript, JavaScript, CSS and English prose, with a rule set for Apple platforms. Design rules run only on web files and native rules only on `.swift`, `.m` and `.mm` files. Coverage is thin for Rust, Go, C and C++, for Jetpack Compose, for ML pipelines and for text in other languages.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `/slop-check` runs but no scan output appears | The command could not run `node`, or the plugin path is wrong | Check that `node` is on the PATH and that `scripts/slop-scanner.mjs` exists in the installed plugin |
| A file scans clean although it clearly has listed words | The project's `.anti-slop/config.json` allows them, the lines carry a marker (see [Exceptions](#exceptions)), or a word from the milder list appears only once | `slop-scanner.mjs stats` lists what is being suppressed in recorded scans |
| A Markdown or text file prints `skipped (prose scope: user-facing)` | Prose files are scanned only when the project lists them | Add the file to `userFacingProse`, or pass `--prose-scope all` for one run |
| A CI scan exits with 2 | A path in the list cannot be read, often a file the diff deleted | Use `--diff-filter=d` on `git diff`, as in the example above |
| `dashboard` prints "Dashboard is disabled" | `.anti-slop/config.json` has `"dashboard": false` | Remove the key and run the command again |

## Changes, contributing, security

- [CHANGELOG.md](CHANGELOG.md): what changed in each version, with the measurements.
- [CONTRIBUTING.md](CONTRIBUTING.md): how to run the tests, and the order for changing a rule.
- [SECURITY.md](SECURITY.md): how to report a vulnerability, and what the scanner reads and writes.

## Third-party notices

Rules, word lists, figures and test pages come in part from four other projects: [vibecoded-design-tells](https://github.com/JCarterJohnson/vibecoded-design-tells) (MIT, Copyright (c) 2026 Carter Johnson), [stop-slop](https://github.com/hardikpandya/stop-slop) (MIT, Copyright (c) 2025 Hardik Pandya), [impeccable](https://github.com/pbakaus/impeccable) (Apache-2.0, Copyright 2025 Paul Bakaus) and [VibeCurb](https://github.com/Yu-369/VibeCurb) (MIT, Copyright (c) 2026 Yu-369). [THIRD-PARTY-NOTICES.md](anti-slop/THIRD-PARTY-NOTICES.md) says what came from where and under which terms.

## License

[MIT](LICENSE)
