# pdf-inspector fork — SaarBarak/pdf-inspector

## What this fork is for

Fixes Hebrew/RTL text-extraction bugs upstream doesn't have a fix for:
two that predate upstream's own RTL work (a wrong visual/logical verdict,
a CID missing from a `ToUnicode` CMap), and three that upstream's Unicode
Bidirectional Algorithm read-back (#552, in 1.21.0) introduced on Hebrew
documents. Consumed by the `anydoc` fork's `[patch.crates-io]` redirect
(see its `FORK.md`) — **this is the repo that actually carries the
behavioral fix**; anydoc's own fork is just wiring.

## Frozen base

`upstream-base` → `firecrawl/pdf-inspector` @ `6723b39` (2026-11-24,
"chore(release): bump package versions to 1.27.1 (#683)"). Upstream
published 1.27.1 to crates.io and PyPI but made no git tag for it; this
commit is the release.

Previous base: `65b7fa1` (2026-09-01, 1.17.0), carried by `v1.17.0-fork.1`.
The move to 1.27.1 was SysAgentsHarness#604.

## What's on top of the base, in order

1. FORK.md (this file).
2. build: let the Python bindings build without the native OCR path.
   `python` was `["pyo3", "ocr"]`, so every Python consumer compiled ONNX
   runtime, a bundled PDFium and a TLS stack whether or not it OCRs
   anything — 262 crates against 99. Now `python = ["pyo3"]`, with
   `python-ocr` for the full path. It fixes nothing about extraction; it
   exists so the `anydoc` fork can pin its *Python* dependency here (see
   below) at a sane install cost. Upstream 1.27.1 still has
   `python = ["pyo3", "ocr"]`.

   **Upstreamable, and worth offering.** It follows upstream's own stated
   intent — the `ocr` feature is commented there as opt-in precisely "so
   default library, renderer-only, and browser consumers do not inherit
   inference or HTTP/TLS", which the Python bindings were quietly
   contradicting.
3. Python tests that run against either build (with or without `ocr`).
4. fix(rtl): let Hebrew orthography overrule a wrong logical-storage
   verdict. Re-port of `f5ff9f7` into upstream's new
   `stored_in_visual_order`. A word-initial Hebrew final form (ך ם ן ף ץ)
   cannot occur, so runs that put more finals word-initially than
   word-terminally are visual storage whatever the geometric walk says.
   Upstream's forward-painted-run votes (#561) do not catch every such
   producer: on Hebrew lecture notes plain 1.27.1 reads 14% of common
   words in order, this fork 100%.
5. fix(cid): read declared CIDs the ToUnicode CMap never names from the
   font. Re-port of `1bee8d1`, now as a repair when the CMap entry is
   built (upstream's design). Upstream's gap interpolation (#568) only
   handles digits and cased letters, never Hebrew. Guarded to holes only:
   not with a subset remap, not when half or more of the declared CIDs
   are missing.
6. fix(rtl): keep break gaps out of a glyph run's word-gap split. Fixes
   #552: one bullet or tab gap (≥ 1 em) made Otsu's split put every word
   gap below the floor and glued the line's words together.
7. fix(rtl): turn round brackets that read back inverted. Fixes #552: it
   un-mirrors every bracket, which inverts them for producers that store
   the logical character. A line whose brackets do not nest as read back
   but do once mirrored is mirrored.
8. fix(rtl): punctuation at a right-to-left line's edge takes the line's
   direction. Fixes #552: a bullet drawn at the right edge of a Hebrew line
   was read last, so the line was no list item (92 → 0 on a Hebrew SOW).

**Dropped at the 1.27.1 move:** `f4ed188` (keep a number separator out of
the forward run unless digits flank it). The code it patched,
`reverse_visual_arabic`, is gone; upstream's UBA read-back (#552) passes
all of its cases (`1.`, `14,`, `3.14`, `(3)`).

Items 6-8 fix regressions upstream introduced and are worth offering
upstream with their tests.

## Why anydoc must pin this fork's *Python* package too

`anydoc` consumes this repo twice: its Rust core links the crate (redirected
by `[patch.crates-io]`), and its Python layer imports the Python package.
Only the first was ever redirected — the second resolves `pdf-inspector`
from PyPI, i.e. upstream, i.e. **without items 4-8**. So anydoc's Azure OCR
path rebuilds documents through unpatched code and Hebrew comes back
character-reversed, in the one fork that exists to stop exactly that.

Measured on a real Hebrew document, same file, same page:

| Path | Result |
|---|---|
| Rust core (this fork, via `[patch.crates-io]`) | `עיריית תל אביב` |
| Python `pdf-inspector` 1.20.0 (PyPI upstream) | `ביבא לת תייריע` |

Verified that pinning anydoc's Python dependency here fixes it through both
APIs that code calls, `extract_pages_markdown_bytes` and
`extract_text_with_positions_bytes`. Item 2 is what makes that pin
affordable.

## Branch

**`develop`** is the one long-lived branch — it accumulates every patch
this fork carries, and releases are tagged directly off it (no separate
release branch; `main` never receives these commits). Renamed from
`rtl-fix`, which itself was renamed from `fix/rtl-upstream-1.17`, which
superseded an earlier `fix/rtl-logical-order` (**not merged into this
line at all** — a rebase makes new commits even for an identical fix, so
that branch is a dead end, kept around only for history/its own tag).
Those version-bearing names are exactly what this rename is meant to stop
happening — `develop` describes the branch's role, not whichever patch
came first.

**Working on it, including in parallel with Saar:** never commit directly
to `develop`. Cut a short-lived branch off it per patch, merge back via PR
when it's done, then re-tag. `develop`'s tip is then always either fully
done or not yet touched — never half-finished — which is what makes
concurrent work by more than one person safe on a single branch.

**`main` stays a plain, untouched mirror of upstream**, not a merge target.

**When to introduce a second branch (a `main-fork` line):** only if either
(a) a release needs to be cut while another patch is genuinely mid-flight
and can't be merged or set aside, as a recurring situation, or (b) two
deployments need to diverge onto separately-maintained patch sets. Neither
applies today.

## Updating to a newer upstream base

Event-driven, not scheduled — do this only when we actually need something
new from upstream. Expect real work: upstream rewrote its RTL code between
1.17 and 1.27, and every behavioral patch had to be re-written rather than
re-applied (see SysAgentsHarness#604 for how the 1.27.1 move was checked).

1. Move `upstream-base` to the new upstream commit.
2. Rebase `develop` onto it.
3. Re-run `SysAgentsHarness`'s Hebrew/RTL suite
   (`tests/test_document_parser.py`) against the rebased build, and compare
   the Markdown of real Hebrew PDFs before and after (reading order,
   brackets, glued words, list items). That suite alone is too thin: it
   passed on builds that reversed whole paragraphs. This repo's own tests
   don't cover real Hebrew documents.
4. Tag the result `vX.Y.Z-fork.N`, where `X.Y.Z` is the upstream base this
   fork sits on and `N` counts this fork's releases against it.

   **Why not `-rtl-fix.N` any more.** That name described the *first* patch,
   not what a tag off `develop` actually is now — the branch was renamed
   away from `rtl-fix` for exactly this reason (see Branch, above), and the
   tags never followed. The RTL fix is permanently part of `develop`; every
   tag carries it, so naming it in the tag says nothing. Patch 4 made the
   mismatch obvious: it is a build change with no RTL content at all, and
   `v1.17.0-rtl-fix.3` would have been actively misleading.

   Existing `-rtl-fix.N` tags stay as they are — they are immutable history
   and the `anydoc` fork pins one of them. Only new tags use `-fork.N`.

### Moving `develop` to the rebased line

A rebase makes new commits, so the rebased branch is not "old `develop`
plus more": it replaces `develop`. A merge would carry every patch twice
(old copies and new ones) and bring back the conflicts the rebase already
solved. This step is therefore the one allowed exception to "changes reach
`develop` through a PR".

1. **Old state:** check that the current `develop` tip already carries a
   release tag (`git tag --points-at origin/develop`). If it does, the tag
   is the backup. If it does not, tag it `archive/develop-<last tag>` first.
2. **`upstream-base`:** move it to the new upstream commit
   (`git tag -f -a upstream-base <commit>`, then
   `git push -f origin refs/tags/upstream-base`). It marks which upstream
   commit the patches sit on: `git log upstream-base..develop` lists exactly
   this fork's patches. The next update starts from it.
3. **`develop`:** force-push it to the rebased tip, with a lease on the old
   tip so nothing pushed meanwhile is overwritten:
   `git push --force-with-lease=develop:<old tip> origin <rebased tip>:refs/heads/develop`.
4. **Other branches** cut from the old `develop` stay as they are, on the
   old base. Whoever picks one up rebases it onto the new `develop` first.
5. **Anyone with a local `develop`:** `git fetch && git reset --hard origin/develop`.

Who is not affected: every consumer pins a tag (SysAgentsHarness, the anydoc
fork, released lines), and no release tag moves.

Done for the 1.27.1 move on 2026-12-01: `develop` moved from `cfc8679`
(still tag `v1.17.0-fork.1`) to the rebased line; `upstream-base` moved
from `65b7fa1` to `6723b39`.

## Adding a new patch

Branch off `develop`, do the work, merge back in, re-tag. Same process as
above, just without the rebase-onto-a-new-base step if the current
`upstream-base` still has everything you need.
