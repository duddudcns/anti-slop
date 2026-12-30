# Third-party notices

anti-slop is released under the MIT license in `LICENSE`. Parts of it come from four other
projects. Paths are relative to this folder.

## vibecoded-design-tells

https://github.com/JCarterJohnson/vibecoded-design-tells, MIT, Copyright (c) 2026 Carter
Johnson, Copyright (c) 2026 J. Carter Johnson. The license text is below.

- **Figures.** The ranked tables in `skills/anti-slop/references/empirical-rankings.md` reproduce
  its results. The Reddit text behind them is not included.
- **Rules.** These 28 rules were adapted from the patterns in its three scanners, and 12 of them
  have been rewritten since. Design: `shadcn-default-card`, `ai-purple-hex`,
  `ai-purple-class`, `purple-blue-gradient`, `cream-serif-default`, `rounded-everything`,
  `neon-glow`, `generic-font`, `hype-copy`, `stock-illustration`. Code: `chat-artifact`,
  `placeholder-comment`, `narrating-comment`, `swallowed-error`, `generic-naming`,
  `boilerplate-marker`. Prose: `antithesis-not-just-x-y`, `antithesis-not-only-but`,
  `assistant-boilerplate`, `assistant-offer`, `dive-in`, `listicle-scaffold`,
  `fast-paced-opener`, `unlock-potential`, `in-conclusion`, `honestly-opener`, `hr-divider`,
  `hype-marketing`. The older `gradient-text` took three of its patterns.
- **Report.** The severity weights and the verdict tiers in `scripts/lib/scan.mjs`, and the
  `unslop-ignore` marker.
- **Text.** Parts of `skills/anti-slop/references/choosing-with-intent.md`, and single passages in
  `writing-patterns.md`, `code-patterns.md` and `design-patterns.md` beside it, are adapted from
  its skill guides.
- **Test pages.** `scripts/test/fixtures/before.html` is its demo page unchanged.
  `editorial-bold.html`, `technical-mono.html`, `utilitarian-fintech.html` and
  `warm-consumer.html` in the same folder are its demo pages with a few lines corrected.

## stop-slop

https://github.com/hardikpandya/stop-slop, MIT, Copyright (c) 2025 Hardik Pandya. The license text
is below.

- **Phrases.** Seven sections of `skills/anti-slop/references/banned-phrases.md` start from its
  lists: throat-clearing openers, emphasis crutches, filler, meta-commentary, vague declaratives,
  performative emphasis and business jargon. Eleven of those phrases are also among the 40 that
  the scanner looks for.
- **Words.** The adverbs in `banned-words.md` beside it start from its list.
- **Text.** The entries on binary contrasts, negative listing, dramatic fragmentation, false agency
  and Wh- openers in `writing-patterns.md` take up its entries of the same names.

## VibeCurb

https://github.com/Yu-369/VibeCurb, MIT, Copyright (c) 2026 Yu-369. The license text is below.

Five entries in `skills/anti-slop/references/design-patterns.md` are adapted from it and say so
there: the Bootstrap fingerprint, scroll indicators in the hero, cards inside cards, the unchosen
easing, and the tells of logos and brand marks. The rules `bootstrap-default-blue` and
`hero-scroll-hint` come from the first two.

## License text of the three projects above

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and
associated documentation files (the "Software"), to deal in the Software without restriction,
including without limitation the rights to use, copy, modify, merge, publish, distribute,
sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or
substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT
NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM,
DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT
OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## impeccable

https://github.com/pbakaus/impeccable, Copyright 2025 Paul Bakaus, Apache License, Version 2.0
(http://www.apache.org/licenses/LICENSE-2.0).

No code was copied. Several scanner rules restate its detection rules as of commit 3671d50f0 in
this project's own code: the contrast, side-stripe, type-floor, reading-mechanics, bounce-easing,
pulsing-dot, marquee, background-pattern, radial-halo, gray-on-color, skipped-heading, glow and
card-trio detectors, and the `DESIGN.md` reader with its `design-system-font` rule. So do its
lessons on comment blanking, class-set scope, unknown values and rule-scoped waivers. The header
of `scripts/lib/design-detect.mjs` names the rules.
