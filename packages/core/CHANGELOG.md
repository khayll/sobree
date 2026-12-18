# @sobree/core

## 0.1.75

### Patch Changes

- 9d1de72: Saving no longer strips the document's supporting parts. Word settings
  (`settings.xml` — default tab stop, compatibility flags), the theme
  (`theme1.xml` — what style font/color references resolve against),
  document metadata (`docProps`, thumbnail included), and customXml data
  bindings now pass through export byte-identical. Even-page header and
  footer parts round-trip too (they rendered as dropped before). A
  Sobree-saved file re-opens in Word with its theme fonts, metadata, and
  settings intact.
- e2a9b3a: After pasting multi-block content, the caret lands AFTER the pasted trailing
  fragment instead of before it. It used to land at the start of the tail block
  — ahead of the merged fragment — so pasting repeatedly inserted each copy in
  front of the previous one: the standalone blocks stacked up in a row while
  the fragments glued together behind the caret. Repeat pastes now lay the
  content down in order, as Word does. Applies to rich HTML paste and the
  structured clipboard, in body paragraphs and table cells alike.
- d10ae54: A table row split across pages no longer re-applies its `w:trHeight`
  minimum to every fragment. Newsletter-style layouts built on a tall
  scaffold row (a 226mm row split across pages rendered as three
  nearly-full-height fragments, one of them blank) now paginate close to
  Word: the snap-ed corpus newsletters dropped from 4 pages to 3 and
  their page-text agreement with the LibreOffice reference jumped from
  0.42/0.23 to 0.86/0.51.
- 0cb3b72: Theme fonts resolve for real. `w:asciiTheme`/`w:hAnsiTheme` references
  now resolve against the document's `<a:fontScheme>` — superseding stale
  literal fonts, as the spec requires — so documents themed with Cambria,
  Arial, Book Antiqua, or Roboto headings stop rendering in hardcoded
  "Calibri Light". Body text inheriting the theme's minor font picks up
  that font's true line pitch (verified against LibreOffice output), and
  saving re-emits the theme linkage so retheming in Word still works.

## 0.1.74

### Patch Changes

- 06292e4: Block-level bookmark markers survive import. `w:bookmarkStart`/`End`
  written as direct children of the body or a table cell (Word's shape
  for TOC targets that open before the first paragraph, and `_GoBack`)
  were silently dropped; they now normalize into the nearest paragraph,
  so PAGEREF/TOC entries pointing at them resolve instead of dangling.
- e4dd4b4: Right-to-left support: `w:bidi` paragraphs render with `dir="rtl"` and
  Word's logical alignment semantics (start/end follow the paragraph
  direction), `w:rtl` runs keep their direction in mixed LTR/RTL text,
  and complex-script sizes (`w:szCs`) round-trip when they differ from
  the Latin size. Explicit-off toggles from RTL-enabled Word installs
  normalize away instead of bloating LTR documents.
- f30fa5a: Word can update the table of contents again after a save. The
  multi-paragraph `TOC` complex field was flattened to its cached entry
  paragraphs on import; the field identity (begin + instruction +
  separate … end) now survives as paragraph membership and is re-emitted
  on export, so the saved document keeps a live, refreshable TOC. A
  first-paragraph entry of a non-hyperlinked TOC — previously swallowed
  with the unterminated field — also survives now.

## 0.1.73

### Patch Changes

- ecb135e: Bookmarks survive a save. `w:bookmarkStart`/`w:bookmarkEnd` markers —
  TOC heading targets, cross-reference anchors, `_GoBack` — previously
  dropped on import, breaking every REF/PAGEREF/TOC field in Word on the
  next open. They now round-trip as zero-length marker runs at their exact
  offsets: no rendered output, no cursor-position impact, carried through
  collaboration. This is the foundation for native cross-reference and
  table-of-contents support.
- 564adf7: Endnotes now round-trip: `word/endnotes.xml` imports into the document
  model, reference marks render as clickable superscripts linking to an
  endnotes list at the document end, and saving emits the part back with
  custom reference marks (`customMarkFollows`) preserved.
- 7319674: Paragraph tab stops (`<w:tabs>`) and paragraph-mark run defaults (the
  `<w:pPr><w:rPr>` font/size an empty paragraph renders at) now survive a
  save. Both imported and rendered but were dropped by the exporter for
  every paragraph — label/value layouts lost their custom stops and empty
  paragraphs their mark font on an open → save cycle. The export fixpoint's
  footnote and comment body comparison is back at full deep equality, which
  these two gaps had forced down to structure-only.
- 1b99adf: Internal hyperlinks and live PAGEREF page numbers. `<w:hyperlink
w:anchor>` now imports as a fragment href, exports back as `w:anchor`,
  and renders as a working in-document link; bookmark markers render as
  addressable zero-width spans. PAGEREF fields nested inside hyperlinks
  (the shape every Word TOC entry uses) survive import as fields, and
  after pagination their page numbers update live to match the actual
  layout — TOC page numbers stay correct as the document is edited.

## 0.1.72

### Patch Changes

- d1620d5: Export serializes anchored floating drawings back to `<wp:anchor>`
  DrawingML: anchored pictures, text boxes (body, fill, border, padding,
  rounded/ellipse geometry) and preset-geometry shapes previously rendered
  and edited fine but were dropped on save. All three OOXML positioning
  forms round-trip (EMU offsets, alignment keywords, wp14 percent
  positions), as do percent sizes, wrap modes, text distances, z-order and
  behind-text. Also fixes anchored frames after a section break addressing
  the wrong paragraph (an index-space mismatch between the importer's
  paragraph map and its consumers) — a wrapping image anchored after a
  break now floats in its real host paragraph. Group frames,
  custom-geometry shapes and header/footer floating drawings remain
  documented exporter gaps.
- b944ee5: Drawing export is now complete for every frame kind the editor models:
  drawing groups (`wpg:wgp`, nested groups, child coordinate systems),
  custom-geometry shapes (`a:custGeom` re-built from the imported outline),
  header/footer floating drawings (re-anchored in their parts), float-placed
  images (wrap side and clearance margins survive instead of degrading to
  inline), and inline drawing groups — pill headings and project entries
  re-emit as `<wp:inline>` groups, picture bands as the anchored pictures
  they were synthesized from. The export fixpoint suite now enforces all of
  these for every corpus document. Remaining documented gaps: shape-only
  inline groups and even-page header/footer parts.
- 926b883: Export now emits `word/footnotes.xml`, `word/comments.xml` and
  `word/commentsExtended.xml`. Footnotes (including custom reference marks)
  and comment threads (author metadata, resolved state, replies) previously
  imported and rendered but were dropped on save — silent data loss on any
  open → edit → save cycle. Reference marks and comment ranges are
  reconstructed in the body (`w:footnoteReference`, `w:commentRangeStart/End`,
  `w:commentReference`), ranges spanning paragraphs stay balanced, and
  body-level ranges don't leak into tables. The export fixpoint suite now
  enforces footnote-body and comment-thread equality for every corpus
  document.
- 42d094a: Content controls (Structured Document Tags) survive a save. Body-level
  `<w:sdt>` wrappers — repeating sections, dropdowns, placeholders, tagged
  template fields — previously flattened to their content on import, losing
  the control's identity on export. Each flattened block now records its
  wrapper (`properties.sdt`, with the `<w:sdtPr>` preserved verbatim), and
  the exporter re-groups consecutive members into the original control.
  Nested controls keep the outermost identity; editing inside a control
  splits it rather than corrupting it. Cell-level and run-level controls
  still flatten (documented gap).

## 0.1.71

### Patch Changes

- fd4f935: Copy and cut now carry exactly what the selection covers. A selection ending
  partway through a paragraph (spanning block boundaries) copied the WHOLE
  endpoint blocks, so pasting reproduced text that was never selected — and a
  cut of the same selection deleted whole blocks, taking unselected text with
  it. The structured clipboard payload now slices the endpoint paragraphs to
  the selected offsets and records WHICH ends were sliced; pasting splices at
  the caret through the same machinery as rich HTML paste. A sliced endpoint
  lost its paragraph mark and merges into the caret paragraph's halves; a
  COMPLETE endpoint (a fully-selected heading ahead of a partial paragraph)
  keeps its paragraph identity and stands as its own block, splitting the
  caret paragraph to make place — mirroring Word's paragraph-mark rule. A
  paste landing at the start of a block no longer leaves an empty paragraph
  above the pasted content. Whole-block copies keep their existing
  paste-as-blocks behaviour, and partial cuts delete only the selected range,
  merging the endpoint paragraphs.
- 99c11b5: Tab / Shift+Tab move between table cells. Core registers `table.cellNext` /
  `table.cellPrev` on the command bus — the selection moves through the table's
  rendered cells in reading order (skipping cells occluded by a vertical merge)
  and the target cell's content is selected, as in Word. The keyboard plugin maps
  Tab / Shift+Tab onto them, gated on availability: outside a table cell the key
  keeps its browser default instead of being swallowed. At the table boundary the
  key is consumed but nothing moves (Word would insert a row there; that
  structural edit is out of scope). `KeyBinding` gains `onlyWhenAvailable` and
  the command bus gains `isAvailable(name)`.

  Also fixes a caret inside a NESTED table reading the inner table's cell stamp
  against the outer table's block — which could resolve to (and write into) the
  wrong outer cell. Nested-table carets now anchor to the outer cell containing
  them.

## 0.1.70

### Patch Changes

- 9ca43ae: Typing, deleting and pasting inside a table cell now go through the ops API.

  Pasting at a caret in a cell inserted the content AFTER the whole table instead
  of into the cell. Tracked-mode typing in a cell was consumed and then dropped —
  with track changes on, cells could not be edited at all. Both had the same
  cause: the ops address `doc.body`, and a cell caret resolves to its table.

  Cell positions (`InlinePosition.cell`) are now AST addresses rather than
  rendered ones, and the renderer publishes the address it used on each cell
  (`data-cell`). A consumer counting `<td>`/`<tr>` indices reads an address that
  diverges from the AST wherever a `vMerge` column occludes a cell, a table
  fragments across a page break, or a header row repeats — so caret restore into
  such a table could already land in the wrong cell, and a write there would have
  edited the wrong cell's text.

  Structural edits in cells (Enter) and ranges spanning two cells are not modelled
  yet; they decline to the native path rather than being consumed, as before. A
  cell holding a list or a nested table isn't addressable by index — the renderer
  groups list items into one element — so edits there decline too.

- 5abf030: Fix a vertically aligned page rendering top-aligned after a reload. A document
  whose section sets `<w:vAlign>` (a centred title page) came back top-aligned
  whenever it was mounted from a Y.Doc — the persisted / collaborative path, where
  the host passes `ydoc` without `initialDocument`.

  The AST was never wrong: `vAlign` round-trips through the Y.Doc fine. Sobree's
  constructor seeded the paper stack's sections BEFORE re-deriving its `PageSetup`
  from the document. Since `syncStackSections` composes section 0 from that setup,
  it published `DEFAULT_PAGE_SETUP`'s "top" and nothing re-pushed sections
  afterwards. The two syncs now run in the same order as the `change` listener,
  which always had it right.

## 0.1.69

### Patch Changes

- 4e28281: Incremental render: an edit now re-renders only the block(s) that actually
  changed, moving every other block's existing DOM node into the new tree
  instead of rebuilding the whole document. Before, every edit ran
  `renderSobreeDocument` → `host.replaceChildren()`, discarding and rebuilding
  all block nodes.

  Gated on an unchanged document structure signature (the context-affecting
  fields a block's render depends on — page-break deferral, section index,
  list grouping, outline, contextual spacing) AND byte-identical block JSON,
  so a reused node's render context is provably identical; any structural
  change falls back to the full render. Output is byte-identical to the full
  render (guarded by a parity test) — this is a pure performance / node-stability
  change. Preserved DOM nodes mean a caret or overlay in an untouched block
  survives an edit, which also steadies remote-cursor overlays and avoids
  re-rendering the whole document when a collaborator edits elsewhere.

- f31ff2f: Model-first editing: every common edit path now flows through the typed ops
  API into the AST, and the DOM is re-rendered from it. Previously most edits
  were applied by the browser's native contentEditable and read back out of the
  DOM — a lossy seam where anything the renderer couldn't express in HTML (and
  anything the browser normalised on its way in) could be silently dropped.
  Typing, Enter, Backspace/Delete (including word-wise), paste and drag-move
  are now all AST mutations; the native path remains only as a fallback for
  positions the ops don't yet cover, such as table cells.

  Rich HTML paste is the visible upshot: pasted content is parsed to blocks and
  runs, so formatting, headings, lists, links and tables survive. It previously
  fell back to `text/plain`, pasting styled content as bare text.

## 0.1.68

### Patch Changes

- 9f488ba: A paragraph-boundary Backspace / Delete (a paragraph MERGE) now runs
  through the typed API even when track-changes is OFF, instead of falling
  through to the browser's native contentEditable. The native merge is
  lossy — Chromium strips inline run formatting (small-caps, colour,
  font-size) off the joined-in content while moving its nodes — and the
  DOM read-back then adopted those stripped runs because the paragraph's
  text had changed. So merging two styled lines (e.g. copy a styled line,
  paste it, Backspace at the next line's start) left the merged-in half
  unstyled. The API merge concatenates the two paragraphs' AST runs with
  formatting intact; only paragraph-boundary deletes are intercepted, so
  ordinary mid-line deletes keep the light native + read-back path.

## 0.1.67

### Patch Changes

- 9a6f61f: Table cells (and paragraphs / runs) with a PATTERN shading now show the
  grey Word paints for them. A `<w:shd>` whose `w:val` is a density pattern
  — e.g. `pct40` — composites the foreground `w:color` over the background
  `w:fill`; with both `auto` (the common "grey divider column" idiom,
  `pct40 auto auto`) that is ~40% grey. The importer dropped any shd with
  `fill="auto"`, so those cells rendered white, and the three renderers
  only read `fill` anyway. `readShading` now keeps a compositing pattern
  even over an auto fill (a `clear`/`nil` fill still paints nothing), and a
  single `resolveShadingColor` composites pattern + fill + foreground to
  the displayed colour for the cell, paragraph, and run renderers alike.

## 0.1.66

### Patch Changes

- 2d0e43a: Architecture: extract the pure inline/range and revision/comment mutation
  engines into `doc/mutations`, so shared document behaviour has one owner and
  `HeadlessSobree` now exposes the same inline-editing + tracked-change review
  surface as the browser editor — `insertRun`, `applyRunProperties`,
  `wrapRange`, `deleteRange`, `get`/`setTrackChanges`, `getRevisions`,
  `accept`/`rejectRevision` (+ format variants), and `resolveComment` /
  `reopenComment`. Adds the typed `sobree.paperLayout` bridge (`papers()`,
  `nearestPaper()`, `nearestZone()`) so plugins resolve page/paper layout
  through a contract instead of hardcoding `.paper*` selectors. Document patch
  types, the page-setup model, and the selection descriptor moved down into
  the layers that own them. Additive and internal-only — no breaking changes.

## 0.1.65

### Patch Changes

- 5c65a72: Dot-leader TOC / list-of-\* lines now render Word-faithfully: the page
  numbers form a clean right-aligned column, the dot leader runs
  continuously from the entry to the number, and long entries no longer
  wrap to a second line.

  First, `planRightTailTab` splits a TOC field's single wrapping hyperlink
  ("entry `\t` page number") around its last (leader/right-stop) tab into a
  before-link (entry, keeping any earlier number→title tab) and an
  after-link (page number), each keeping the href — so the number
  right-aligns at the stop instead of the `tab-size` fallback overflowing
  onto a second line. That returned the cms report to 10 pages and closed
  the fedramp report's 2-page overshoot (both matching LibreOffice).

  Second, the page number is given a DEFINITE, content-derived width (`ch`,
  from its own character count) with `text-align: right`. It was a flex
  item beside the elastic 512-glyph leader, and Chromium mis-computes such
  a span's content-based main size as 0 on indented rows, collapsing it so
  the dots bled across the number and it sat short of the stop. The `ch`
  box sidesteps that intrinsic size; a wider glyph overflows into the
  leader rather than clipping, so the box stays tight and the dots meet the
  number. The box is applied only to leader lines — a leaderless right-tab
  (e.g. an "org … Page N" footer) sizes its tail naturally. The flex `gap`
  on the spread is also dropped so the leader runs flush from entry to
  number, as Word draws it; the space-run (label/value) spread keeps its
  separation from `justify-content: space-between`.

## 0.1.64

### Patch Changes

- 6bfa5d5: Paragraph-mark run properties (`<w:pPr><w:rPr>`) no longer resize a
  paragraph's content runs. Per ECMA-376 §17.3.1.29 the paragraph mark's
  rPr styles only the ¶ glyph, so content runs inherit their size from the
  style cascade, not the mark. Overriding with the mark rendered a legend
  line at its 12pt mark size over 10pt cascade content — ~20% too wide,
  running under a behind-text corner logo.

  The element's line-box strut and its `lineRule="auto"` leading font now
  follow the paragraph's DOMINANT content font and size (most characters,
  resolving each run through its character style), instead of the cascade
  default. A dense 9pt form under a 12pt cascade no longer draws 12pt line
  boxes and grows a page; a 12pt body with a stray smaller run keeps its
  12pt strut. An empty paragraph is unchanged: its ¶ mark IS the content,
  so the mark still sizes it.

## 0.1.63

### Patch Changes

- 66f4e7f: Paragraph-anchored frames measure from the paragraph's TOP again —
  reverting the baseline rule from the previous release. Controlled
  fixtures (varying font sizes, multi-line anchors, table-adjacent
  paragraphs) show Word/LO resolve `relativeFrom="paragraph"` at the
  paragraph top invariantly; the baseline fit matched one document
  whose ~0.15in displacement remains unexplained and is tracked
  separately.

## 0.1.62

### Patch Changes

- 8c7a2f9: Paragraph-anchored floating objects hang from the anchor line's
  BASELINE, matching Word and LibreOffice — not from the paragraph's
  border-box top, which painted a logo anchored to a one-line legend
  over the legend's own text. The baseline is measured with a
  zero-font-size inline probe (an empty inline box sits exactly on the
  baseline), so no font-metric tables are involved.

## 0.1.61

### Patch Changes

- 94ee70b: Lato line heights use the font's usWin metrics (1.439×) — Word and
  LibreOffice size lines from OS/2 usWinAscent+Descent, and Lato is a
  font where those diverge sharply from the hhea table (1.2×). A recipe
  card's table rows each rendered ~2pt short, accumulating ~0.4in by the
  bottom of the page and floating the anchored logo above its Word
  position. When a font's metric tables disagree, the win metrics are
  the rule.

## 0.1.60

### Patch Changes

- c160ef2: `<w:tblLayout w:type="fixed"/>` dxa tables lay out on Word's column
  grid. Grid-locked tables (pct-width and now fixed-layout dxa) emit a
  `<colgroup>` of per-grid-column percent shares + `table-layout: fixed`
  — replacing the per-cell width stamping, which CSS fixed layout only
  reads from the FIRST row's cells and therefore broke whenever the
  first row spanned the grid (a recipe card's full-width title row
  degraded every later row to equal columns; its six 0.70in nutrient
  columns now match Word). The paginator's table-fragment machinery is
  colgroup-aware at both ends: per-page clones carry a copy of the
  colgroup, and rejoining fragments moves only THEAD/TBODY sections —
  the previous concatenating merge accumulated one colgroup copy per
  fragment, multiplying the column count under fixed layout so the real
  columns shrank every repagination pass (a one-table CV exploded from
  2 pages to 27, one shrunken row per page).

## 0.1.59

### Patch Changes

- 25d35ad: One flow-rendering contract everywhere: the body, header, footer,
  footnote zone, inline-frame bodies, and anchored text boxes share a
  `sobree-flow` class, and every content-styling rule (links, cell
  paragraph metrics, outline numbering, hanging-indent lists, bordered
  tables, columns, tab-spread lines) is scoped to it instead of the body
  container alone. Zones and text boxes previously missed a dozen rules
  — a footer with a list or table rendered unstyled, and tab lines
  spread only in the body.

## 0.1.58

### Patch Changes

- 54179cf: Tab-spread layout applies inside header/footer zones — the flex rules
  were scoped to the body content only, so a footer's tab line rendered
  unspread: the date wrapped onto two lines and the sentence ran full
  width into the corner logo instead of right-aligning at its tab stop.
  A zone is flow + floats like the body; its tab lines now lay out
  identically.

## 0.1.57

### Patch Changes

- 8bf75ac: Form-document fidelity, four fixes: (1) `<w:sym>` symbol-font glyphs
  import — a HACCP form's Wingdings ❑ checkboxes render via a Unicode
  mapping for the common glyphs (checkbox family, check/cross marks,
  bullets), with a private-use-codepoint fallback; (2) whitespace passes
  through verbatim — the old collapse of 4+-space runs (a fallback-font
  compensation obsoleted by proper font loading) destroyed layouts that
  push a label right with literal spaces; (3) tab stops accumulate
  through the property hierarchy per §17.3.1.38 and multi-tab lines walk
  one stop per tab — a footer's "date, tab, tab, sentence" lays out as
  Word's single spread line instead of stacking; (4) the anchored-frame
  paragraph lookup skips container-local block indices — a logo anchored
  to the last body paragraph no longer paints at the top of the page off
  a table-cell paragraph's index stamp.

## 0.1.56

### Patch Changes

- e399a1b: A pure decoration inline frame (shapes only) keeps its declared
  `<wp:extent>` box instead of stretching to its host column — a CV's
  photo-placeholder rectangle renders at its true 0.6×0.7in portrait
  aspect. Percent-width tables now lay out on Word's column grid
  (`table-layout: fixed` + per-cell grid shares), so the placeholder's
  column keeps its designed width whatever the cell contains; dxa-width
  tables keep content-driven layout until the `<w:tcW>` preference
  layer lands.
- 857fa36: Infeasible keep-with-next chains now degrade the way Word does —
  pairwise: when a block fits on the page but its keepNext successor's
  first line doesn't, that ONE block moves to the next page, with no
  cascade to its own predecessor. The previous fallback packed the page
  to exactly 100% and broke mid keep-pair; a CV's "Achievements:"
  heading and bullets landed on the page bottom where Word pushes them
  over.
- a3758cc: Tables honour `<w:tblW w:type="pct">` percent widths — a banner table
  declaring 103.3% of the text column now reaches past the margins to
  meet the page-frame decoration, centred with symmetric overhang, the
  way Word lays it out. Percent widths were previously ignored and the
  banner stopped short of the frame.

## 0.1.55

### Patch Changes

- 28cca43: Anchored frames honour Word-2010 percent sizing
  (`wp14:sizeRelH`/`sizeRelV` `pctWidth`/`pctHeight`): the rendered size
  derives from the page or margin box instead of the stale
  `<wp:extent>` snapshot. A CV's footer page-frame declares 108.5% of
  the margin box beside an extent computed under different margins —
  honouring the extent drew the decorative ring 0.27in too far into the
  page on every side, doubling its apparent thickness.
- 2e995c0: Calibri and Cambria (and their metric-clones Carlito/Caladea) line
  heights now use their real font metrics for Word's `lineRule="auto"`
  spacing: Calibri's natural single-line height is 1.2217× the font size
  (hhea tables), not the serif 1.15× applied uniformly before. Every
  Calibri document rendered ~6% denser than Word — a CV packed 7 extra
  lines onto a page and broke pages early; page 2 now ends within a few
  lines of Word's boundary.
- db1af47: Explicit `w:val="nil"` / `"none"` cell borders now suppress the table
  grid on that edge instead of inheriting it. Banner tables declare a
  fully-bordered grid at table level and carve the clean design per
  cell — a CV's name box stayed outlined but its email row and photo
  column grew grid lines Word never draws.
- fff882f: DrawingML colours honour the `<a:alpha>` transform — semi-transparent
  fills emit `rgba()` instead of flattening to opaque. Layered page
  designs rely on this: an 83%-white rectangle over a grey texture ring
  is the LIGHTER inner frame of the design; painted opaque it erased
  the band entirely.
- fd75496: Duotone-textured theme fills resolve to the texture's TRUE average
  colour: the theme image is decoded once at import, its mean linear
  luminance measured, and the duotone endpoints (keyed dark→light by
  lightness, not listing order) blended at that point. The previous
  endpoint-midpoint stand-in rendered a CV's page-frame ring a heavier,
  darker grey than Word; it remains the fallback where image decode is
  unavailable.
- e74f5b0: Anchored text boxes keep their container shape's preset geometry — a
  decorative page frame authored as an EMPTY text box with a rounded-rect
  `<a:prstGeom>` now renders rounded corners, the same as its bare-shape
  twin (a CV's frame was rounded on page 1 but square on pages 2+ purely
  because the two parts wrapped the same shape differently).

## 0.1.54

### Patch Changes

- a0b78f8: Table row heights and theme fill-style resolution. `<w:trHeight>` now
  imports and renders (`atLeast` = CSS min-height semantics on the row,
  `exact` flagged) — banner tables get their designed tall name rows
  instead of collapsing to text height. A shape's `<a:fillRef>` resolves
  through the theme's actual fill-style lists: solid entries substitute
  the shape's placeholder colour, gradient entries render as CSS
  gradients, and duotone-textured background entries paint their duotone
  midpoint — a CV template's rounded page-frame ring now shows in its
  light grey instead of flattening to invisible white. The paginator's
  tall-row splitter only splits rows whose CONTENT is tall; rows tall by
  declared minimum (newsletter layout scaffolds) stay monolithic and
  break between rows like Word.
- 46d0bcd: Keep-with-next chains longer than a page now degrade to natural page
  breaks, and consecutive forced page breaks coalesce. A document styling
  every job-title / company / spacer paragraph as a keepNext heading
  chains dozens of blocks; every break inside the chain is forbidden, and
  the paginator picked the earliest equally-forbidden candidate — one
  near-empty page per block (a CV exploded from 3 to 13 pages). Word
  breaks an infeasible keep chain at the natural page boundary, and a
  page-break-before at the top of an already-fresh page is satisfied,
  not stacked into a blank page (thesis front matter rendered a blank
  page between two title pages). Widow/orphan back-off also no longer
  retreats INTO a forbidden keep break.
- f3b4b83: Inline geometric shape decorations (photo-placeholder rectangles and
  similar `wps` shapes without text) now paint their outline. The
  importer already resolved the shape's theme border color and width;
  the inline-frame renderer applied only the fill, leaving the square a
  borderless blob where Word draws a thin themed line around it.
- 42e05fe: Text after a `<w:br/>` inside the same run is no longer dropped. A
  break is run _content_ interleaved with `<w:t>` text, not a run type —
  Word emits a single run containing a break followed by text when the
  author types Shift-Enter mid-sentence and keeps typing. The importer's
  early-return on the first break discarded both the line break and every
  character after it (a CV lost "First-class " from its education
  section; a hospital letterhead lost its whole department line). Runs
  are now read as ordered segment sequences split at break boundaries,
  each keeping the run's formatting.
- f27ae72: Header/footer fidelity for documents with title pages and designed
  zones. Four fixes that together restore Word's rendering of a CV whose
  zones carried the page design: (1) zone selection is exact-type with
  per-type inheritance (OOXML §17.10.3-6) — a titlePg document's missing
  first footer renders BLANK on page 1 instead of borrowing the default,
  a first-only header no longer leaks onto later pages, and a section
  declaring only a first footer still inherits the default footer for
  its body pages; (2) anchored frames understand all three OOXML
  positioning forms — EMU offsets, `<wp:align>` keywords (center/right/
  bottom), and Word 2010 percent offsets (`wp14:pctPos*Offset`),
  including the `mc:AlternateContent` wrapper Word puts around percent
  positions — so centred page frames and bottom-anchored footer bars
  land where Word puts them instead of the top-left corner; (3) an
  explicit `<a:noFill/>` (and `<a:ln><a:noFill/>`) overrides the shape
  style's fill/line reference, and a direct outline width merges with a
  style-referenced colour — outline-only frame decorations stop painting
  as opaque white boxes and keep their thin themed line; (4) PAGE /
  NUMPAGES fields inside zone-anchored textboxes substitute the live
  page number per page instead of showing Word's stale cached value.

## 0.1.53

### Patch Changes

- d15b17c: Table styles' own paragraph/run defaults now apply to every paragraph
  inside the table, layered between the document defaults and the
  paragraph's style (ECMA-376 §17.7.2). Word's built-in `TableGrid`
  declares single line spacing and zero after-spacing exactly this way —
  cell paragraphs previously fell through to the document defaults
  (`line=276 after=200` in the common Word template), rendering every
  cell ~1.4pt per line taller than Word/LibreOffice and spilling
  table-heavy documents onto extra pages. The mechanism is general: any
  `w:tblStyle` chain's `pPr`/`rPr` participates in the cell cascade, and
  a paragraph style inside the cell still overrides the table layer.

## 0.1.52

### Patch Changes

- 07e477d: Honest page budgets for re-plan tail pages, and trailing blank pages
  render like Word's. A repagination that produced MORE pages than were
  previously measured handed the new tail pages the nominal page budget
  instead of the measured per-page geometry (footer/footnote reservations
  included) — table rows packed against the inflated budget rendered over
  the footer zone. Tail pages now extend the last measured page's budget.
  Trailing all-empty pages are no longer force-absorbed onto the previous
  page: when trailing empty paragraphs fit the last content page the
  paginator keeps them there as before, and when they genuinely overflow
  they get the real blank page Word and LibreOffice print.

## 0.1.51

### Patch Changes

- 1fe74c0: Footer zones render like the body. Rich header/footer content no longer
  inherits the zone's centred presentation default — alignment belongs to
  each paragraph's own properties, and Word's default is left; centring
  now applies only to legacy string-template zones ("Page {page} of
  {pages}"). And `<a:spAutoFit/>` text boxes size to their TEXT: the
  stored extent is only the last-saved size that Word/LibreOffice re-fit
  on layout, so pinning it floated ljmu-letterhead's footer address block
  ~13mm above Word's position (with the slack inside the box); the
  auto-fit flag is read off `<wps:bodyPr>`, drives content-driven height
  in the renderer, and round-trips through the Y.Doc.
- 388cc6a: A host paragraph's tab grid no longer leaks into its inline frame's
  text. `tab-size` is CSS-inherited, so the host paragraph's `<w:tabs>`
  (applied to the frame wrapper with the rest of its properties) shadowed
  the document's default tab grid for every paragraph inside the box —
  ljmu-letterhead's footer socials line inherited the Footer style's
  4513-twip centre stop as a 79.6mm tab advance and wrapped onto two
  lines where Word's 720-twip default grid keeps it on one. Word resolves
  a textbox's inner paragraphs against their OWN stops, falling back to
  the document default.
- 463efef: Inline text boxes and image source crops import faithfully. A lone
  `<wp:inline>` text box (`wps:txbx`) was silently dropped — the guard
  that skipped it deferred to a removed legacy pass, so a letterhead
  footer holding its address block in one inline text box rendered
  empty; it now imports as an InlineFrame, and header/footer parts run
  the same inline-frame pass as the document body. `<a:srcRect>` image
  crops are read (fractions on the AST), rendered via a clipping wrapper,
  re-exported, and survive the Y.Doc round-trip — a multi-logo strip
  cropped to one logo no longer shows the whole strip squeezed into the
  extent.

## 0.1.50

### Patch Changes

- 49f44eb: Table cells drop the space-after of their LAST block — the semantic rule
  Word and LibreOffice apply (LO's Word-compat "AddParaTableSpacing") —
  replacing the value-matching tightener that zeroed only margins equal to
  the 240-twip default. The heuristic missed other document defaults
  (nih-icsc's 200-twip after-spacing kept ~13px on 100+ single-paragraph
  table rows — 2 extra pages vs LibreOffice) and its companion line-height
  clamp (1.05–1.29 → 1) started mis-firing on every cell paragraph once
  explicit natural-leading line-heights landed. Inter-block spacing inside
  cells is preserved as authored.
- d7ec740: Complex fields (`w:fldChar`/`w:instrText`) are read child-by-child
  within each run — per ECMA-376 they are run CONTENT, and producers may
  legally pack a whole field (begin + instruction + separate + end) into
  one run. Packed PAGE/NUMPAGES footers ("Page 1 of 2") previously lost
  the instruction and swallowed neighbouring literal runs.
- d7ec740: Charge Word's real page-fill budget after hard breaks: only the
  broken-to paragraph's own space-before starts the new page (the
  previous paragraph's space-after dies at the old page bottom), box
  heights and inter-block gaps measure sub-pixel instead of integer px,
  and twip→mm conversion is sub-twip exact (no ±0.5mm distortion per
  spacing value). Thesis title pages that spilled a line onto an extra
  page now break where LibreOffice does.
- d7ec740: Right-aligned tab stops render TOC-style "entry … page number" lines:
  the tail right-aligns at the stop position and the gap fills with the
  stop's `w:leader` glyphs (dot/hyphen/underscore/middleDot/heavy) on the
  text baseline. Style-declared `<w:tabs>` now reach the cascade (Word's
  built-in TOC styles put the stop on the STYLE). Previously the stop was
  treated as a left tab, wrapping every TOC entry's page number onto a
  second line.
- d2f5da7: Render single line spacing (`lineRule="auto"`, `line=240`) at the font's
  natural leading instead of CSS `line-height: normal`. Browsers resolve
  `normal` from rounded font metrics that differ per engine, OS and device
  pixel ratio (Times New Roman 12pt measured 18px, 18.398px and 18.5px
  across Chromium environments), so page fill — and page break positions —
  silently changed with the viewer's machine. Word and LibreOffice always
  lay out single spacing at the font's design leading (1.15 × font size,
  e.g. 13.8pt for 12pt Times New Roman), which is the same formula every
  other `auto` multiplier already used. Pagination is now deterministic
  across environments; gatech-thesis-template's live page count converges
  to LibreOffice's (23 = 23).
- 776c5aa: Tab-spread layouts keep the separator characters in the document text.
  The flex spread that lays out "label<tab>value" / TOC leader lines
  consumed the tab (or space run) entirely, corrupting the paragraph's
  text: copying a line yielded "labelvalue", the DOM→AST serializer lost
  the separator, and text-level comparisons unmatched every spread line.
  The characters now live in a zero-width span inside the spread — the
  flex layout still carries the geometry, the text carries the document.

## 0.1.49

### Patch Changes

- 0772e5e: Honour `<w:keepNext/>` and `<w:keepLines/>` from the style cascade and
  direct paragraph formatting. Word's heading styles declare both (ACM's
  `Head2` inherits them from the built-in `Heading2` via `basedOn`), but the
  style importer never read them, so the paginator happily stranded headings
  at the bottom of a page — a break Word never produces. The flags (plus
  `<w:pageBreakBefore/>`, previously lost on DIRECT paragraphs) are now read
  tri-state at both homes — style pPr and direct pPr — so an explicit
  `w:val="0"` overrides an inherited flag, and they round-trip through
  export. A paragraph's `keepLines` maps to per-line keep-together boxes in
  the paginator, keeping its `keepNext` and widow/orphan metadata intact
  (collapsing it to a monolithic group box would have discarded them).
- 2837a11: Match Word's page-fill budget: suppress space-before at the top of a page
  and stop double-counting single-line paragraphs' margins. Word ignores a
  paragraph's "space before" when it lands at the top of a page through an
  automatic break (honouring it after an explicit page break) — Sobree kept
  the margin, wasting up to a heading's spacing on every such page. Worse,
  the paginator's box measurement ADDED `margin-top` to every single-line
  paragraph's height even though the inter-block glue already carried that
  gap, so pages holding several spaced headings ran a phantom ~15-25px
  fuller per heading and broke a paragraph or two earlier than
  Word/LibreOffice. With both fixed, page fill matches Word's budget —
  acm-submission-template renders 13 pages breaking mid-paragraph exactly
  where Word does (was 14), and other over-paginating fixtures move toward
  LibreOffice's counts. Explicit `<w:pageBreakBefore/>` paragraphs keep
  their space-before, now correctly charged to the new page.
- 2837a11: Widow/orphan control now defaults to Word's semantics: at least 2 lines
  of a split paragraph on each side of a page break (`<w:widowControl/>`
  is ON by default and PREVENTS single lines; the old 1/1 default read it
  backwards). A heading can no longer sit at a page bottom with a single
  orphan line of its following paragraph — acm-submission-template's
  page 1 now ends exactly where Word's does, with the Introduction
  heading opening page 2.

## 0.1.48

### Patch Changes

- 23f300d: Honour `<w:contextualSpacing/>` so runs of same-style paragraphs render
  tight. Word omits a paragraph's before/after spacing when the adjacent
  paragraph shares its style (ECMA-376 §17.3.1.9) — the classic case being a
  double-spaced thesis body or a bulleted list. Sobree ignored the flag, so
  every such paragraph kept its cascaded `after` (e.g. the docDefaults' 160
  twips ≈ 3 mm), inflating page count: the WSU thesis template, where 341 of 378
  paragraphs carry the flag, rendered 32 pages against LibreOffice's 27. The
  importer now reads the toggle from both direct `pPr` and the style cascade,
  the renderer drops the matching margin only when the neighbour actually shares
  the paragraph's style, and the exporter writes it back. WSU drops 32 → 30
  (body line-pitch and per-paragraph spacing now match LibreOffice exactly);
  docs that don't use the flag are unchanged (ACM 13 = 13, NIST SSP 19).

## 0.1.47

### Patch Changes

- da4b3ad: Honour an explicit toggle-off in a paragraph/character STYLE. A style can turn
  off a run toggle it inherits from its `basedOn` chain with `<w:b w:val="0"/>` —
  the ACM reference-format paragraph (`ACMRef`) switches off the bold it inherits
  from `Titledocument`, so the citation renders upright while the "ACM Reference
  Format:" heading stays bold. The style importer dropped that explicit `0` (it
  only kept `true`), so the cascade kept the parent's bold and the paragraph
  rendered bold. Styles now record the explicit `false`, and the cascade resolver
  treats it as a definite reset (an inherited toggle re-declared as `true` still
  XORs to off, as before). Completes the toggle-property model from the previous
  release, which fixed this only for direct run formatting.
- 69992a9: Unify the two `<w:rPr>` (run-properties) importers into one reader.
  `<w:rPr>` is a single OOXML concept with two homes — inside a `<w:r>`
  (direct run formatting) and inside a `<w:style>` (a style's run defaults) —
  but the importer parsed each with its own function, and the two drifted.
  They now share one `readRunProperties(rPr)` that returns the native
  `RunProperties` directly (dropping the redundant `RunFormat` intermediate
  type and its mapping layer). Two latent bugs the drift had caused are fixed
  as a result: a DIRECT run's underline now keeps its full style
  (double / dotted / dashed / wave) instead of collapsing to single, and a
  direct `<w:color w:val="auto"/>` that resets an inherited colour back to
  automatic is now honoured (previously dropped, so the run stayed coloured).

## 0.1.46

### Patch Changes

- b305cf5: Resolve OOXML toggle run properties (`caps`, `bold`, `italic`, `strike`) by XOR
  across the style cascade, the way Word does. They were applied as inheritable
  CSS at BOTH the block element and each run — and CSS can only OR them, so a
  `caps` paragraph style plus a `caps` character style DOUBLED into ALL-CAPS
  instead of cancelling (the ACM author names rendered "FIRST AUTHOR'S NAME"
  instead of "First Author's Name").

  Toggles now resolve once per run: the paragraph-style run defaults XOR the
  character style, then direct formatting overrides absolutely (the importer keeps
  an explicit `<w:b w:val="0"/>` as `false` so it can). The block element no longer
  emits inheritable toggle CSS — it can't XOR — so the renderer applies each run's
  resolved toggle exactly once. Single-level caps (a lone style `<w:caps/>`, e.g.
  a résumé name banner) still uppercase; bold/italic are unaffected in the common
  single-level case. `caps: false` round-trips through the Y.Doc.

## 0.1.45

### Patch Changes

- 124e9cb: Two coupled pagination/spacing fixes.

  **`atLeast` / `exact` line rule.** The renderer only honoured `lineRule="auto"`,
  so paragraphs with `<w:spacing w:lineRule="atLeast" w:line="N"/>` (every ACM
  style; common in academic templates) fell back to the font's natural leading and
  rendered ~25% too tight. `atLeast` now applies the absolute minimum line height
  when it exceeds the natural leading (matching LibreOffice exactly — e.g. an
  abstract at 12pt, body at 13.5pt), leaving `normal` otherwise so a taller inline
  still grows the line.

  **Per-page pagination budget.** The page budget was taken from page 1's content
  area, which is shrunk by page-1-specific reservations (a first-page footer, a
  footnote), then applied to every page — so all pages under-filled (the ACM
  template's page-1 footnote stole ~72pt from all 15 pages). The baseline is now a
  normal page's body area (paper height − header reservation − nominal bottom
  margin), and per-page budgets are measured from each paper's OWN geometry, so a
  page-specific footer/footnote shrinks only that page.

  Together these make most multi-page corpus fixtures match LibreOffice's page
  count exactly (ieee-trans, gatech, jellap, complex-multipage, lease, healthcare,
  pentest, nih, …) with faithful line spacing. A few remain ±1; wsu-thesis and
  fedramp still over-count from a separate, pre-existing cause.

## 0.1.44

### Patch Changes

- e9759d2: Render a footnote's custom reference mark. Word lets a footnote use a custom
  mark instead of the auto-number via `<w:footnoteReference w:customMarkFollows="1">`
  followed by the mark text (e.g. an author "_" footnote). Sobree dropped that
  trailing text and rendered the auto-number "1" at both the reference and the
  footnote body ("1. _ Place…"). The importer now captures the custom mark onto
  `FootnoteRefRun.customMark`; the reference renders the mark, and the footnote
  body — whose text already carries the mark — drops its `<ol>` counter so it
  isn't doubled. `customMark` round-trips through the Y.Doc by construction.

## 0.1.43

### Patch Changes

- 2ee621e: Stop over-paginating plain text-flow documents. Sobree honoured Word's
  `<w:lastRenderedPageBreak/>` hints as forced page breaks whenever a doc had
  ≥10 of them — a band-aid for frame-heavy layouts (complex-multipage's 32
  inline-frame pills) whose heights the paginator estimates imperfectly. But for
  a plain-flow document those stale hints, which mark where Word _last_ broke,
  don't line up with Sobree's own (accurate) pagination and strand half-empty
  pages: the ACM submission template blew up from 13 pages to 17. Honouring the
  hints is now gated on the document actually having inline-frame groups, so
  plain-flow docs re-paginate fresh per ECMA-376. ACM drops 17 → 13 (matching
  Word); other hint-heavy reports improve too (wsu-thesis 38 → 32,
  fedramp 47 → 37); frame-heavy docs (complex-multipage) are unchanged.

## 0.1.42

### Patch Changes

- f6c7902: Lay out a horizontal band of anchored pictures as a row instead of scattering
  it. Flyers place several `<wp:anchor>` photos side-by-side at a fixed position
  to form a banner strip (the USDA farm-loss handout's three portraits). Each was
  converted to a CSS float and pushed to whichever margin it sat nearer, so the
  row collapsed and body text filled the gaps. Such a group — two or more
  displacing-wrap pictures sharing one empty anchor paragraph and a vertical band
  — now coalesces into a single in-flow `InlineFrame` (the same height-reserving
  wrapper inline drawing groups use), keeping the row and letting the body text
  flow below it. A lone wrap-around image still floats as before.

## 0.1.41

### Patch Changes

- 1eba390: Render the document page background colour. Word stores a page colour as
  `<w:background w:color="RRGGBB"/>` and shows it in print layout when
  `<w:displayBackgroundShape/>` is set in settings — Sobree parsed neither, so a
  flyer with a full-page peach background (the USDA farm-loss handout) imported on
  plain white. The importer now reads the gated background colour onto
  `document.settings.pageBackgroundColor`, and the renderer paints every `.paper`
  with it (falling back to white when absent). Theme-colour and VML-fill
  backgrounds aren't modelled yet.

  Also fixes a Y.Doc round-trip gap: the projection only re-attached
  `document.settings` when `defaultTabStopTwips` was present, so a doc whose
  settings were a page background (or `noColumnBalance`) alone lost them on
  refresh / collab join. Settings now survive whenever any field is set.

## 0.1.40

### Patch Changes

- 624ab1a: Anchor the page footer the `w:footer` distance from the page bottom, the way
  Word does, instead of floating it at the top of the bottom margin. The footer
  zone filled the whole bottom margin and top-aligned its content, ignoring the
  parsed `<w:pgMar w:footer>` offset — so a short footer sat almost a full
  bottom-margin too high and could collide with a body-anchored frame that
  legitimately extends into the bottom margin (e.g. a full-page content card,
  where the footer text overlapped the card's bottom edge). The footer content is
  now bottom-aligned within the zone and lifted by the footer offset, so a single
  line lands `footerTwips` from the page edge — matching Word / LibreOffice for
  small offsets while preserving the previous position when the offset equals the
  bottom margin.

## 0.1.39

### Patch Changes

- 0777f99: Resolve shape outlines declared as a style reference. Ribbon-inserted gallery
  shapes record their default outline only as `<wps:style><a:lnRef idx>` — the
  colour on the ref, the width as an index into the theme's `<a:lnStyleLst>` —
  with no direct `<a:ln>` in `spPr`. Those borders previously imported as
  nothing; they now resolve (colour from the ref, width from the theme line
  style; `idx="0"` is the explicit no-line slot), mirroring the existing
  `fillRef` fallback so gallery shapes carry their full chrome.

## 0.1.38

### Patch Changes

- f956167: Render left, up, and down block-arrow shapes faithfully. DrawingML's
  `leftArrow` / `upArrow` / `downArrow` presets previously fell back to a plain
  rectangle; they now expand to real arrow outlines, generalising the existing
  `rightArrow` into one parametrisation (shaft + triangular head, honouring the
  `adj1`/`adj2` adjustment handles) oriented per direction.

## 0.1.37

### Patch Changes

- 0156e65: Two more Word column features:
  - **Column separator (`<w:cols w:sep="1">`)** — draw a thin vertical rule
    between columns. The renderer splits the inter-column gap around a centred
    1px rule on each boundary.
  - **`<w:noColumnBalance/>`** — the compatibility flag that disables column
    balancing at continuous section breaks document-wide. When set, every
    multi-column section fills column-first instead of balancing its last page.

  Both round-trip through the AST (`SectionColumns.separator`, `doc.settings.
noColumnBalance`). The playground `/try` Field Almanac now shows a column
  rule in its two-column body.

## 0.1.36

### Patch Changes

- fbb57b7: Multi-column sections now fill column-first when they end at a hard page
  break, matching Word. Word balances a section's columns only at a
  continuous section break (or document end); a section terminated by a
  `nextPage` / `evenPage` / `oddPage` break fills column 0 to the page bottom,
  then column 1 (newspaper order). The renderer previously balanced every
  multi-column section's last page, so a short two-column page that Word would
  fill came out as two half-height columns. The balance-vs-fill decision is now
  driven by the terminating section break type, and a section begun by a hard
  page break also gets the whole page as its first-column budget (it starts on
  a fresh page). No API change; affects only how multi-column sections paginate.

## 0.1.35

### Patch Changes

- fa0e1b7: Copy, cut, and paste whole blocks. Copy/cut now write the selected
  block(s) to the clipboard as a structured payload
  (`application/x-sobree-blocks+json`, plus a `text/plain` fallback), and
  paste inserts them as fresh blocks below the caret — instead of the
  browser default, where a styled paragraph or table came back as plain
  runs in the current block. Cut also removes the blocks (in track-changes
  mode they're marked deleted). A selection that spans whole blocks (or
  covers one end-to-end) is treated structurally; a partial in-block
  selection stays a plain-text copy/cut. Adds two CI regression suites: the copy-block →
  paste-below round-trip, and a per-block-type property-isolation check that
  mutates a block and asserts the deep-diff of the whole AST touches only
  the intended properties.

## 0.1.34

### Patch Changes

- f176c9d: Keep the caret in place when a remote Y.Doc update re-renders the editor.
  A provider update that arrives with a non-local origin — a collaboration
  peer, or y-indexeddb's async load completing just as the user starts typing
  — ran through `adoptYDocState`, which rebuilt the whole DOM without saving
  the selection, so the browser reset the caret to the top of the document
  mid-type. It now captures and restores the selection around the rebuild
  (the same block-ref save/restore `commit()` uses), so the caret stays where
  the user was typing whenever its block survives the update.
- f176c9d: Internal refactor: clarify DrawingML and PaperStack ownership boundaries.
  Split DrawingML inline vs anchored handling into `drawing/` helper modules,
  extract the PaperStack repagination retry loop into a testable orchestrator
  behind a host interface, and document the renderer/DOCX ownership boundaries.
  No public API or behaviour change; backed by focused DrawingML textbox
  round-trip coverage.
- f176c9d: DOCX import: render gallery-styled DrawingML shapes and inline placeholder
  boxes that previously imported invisible or vanished.
  - **Shape style-reference fill/geometry.** Shapes inserted from Word's
    gallery carry their fill only as a theme style reference
    (`<wps:style><a:fillRef>`), never a direct `<a:solidFill>` — so step
    banners, header pills, and the "Continue reading" arrow imported with no
    fill and vanished (taking any white text on top with them). The shape
    reader now falls back to the style fill reference, resolving its theme
    colour the same way direct fills are (`idx="0"` stays "no fill"). Adds
    preset-geometry expansion so a `rightArrow` renders as an arrow, and maps
    `round2SameRect` to a rounded rect.
  - **Inline textbox rows.** A paragraph holding several tab-separated inline
    textboxes (a row of "Place Illustration here" placeholders) was collapsed
    to a single box. The inline-frame parser now claims bare inline textboxes
    when a paragraph holds a row of them and lays them across the content
    column at the paragraph's tab stops; a lone inline textbox still flows
    through the body as before. The inline-frame renderer now also paints a
    textbox border, so the placeholder boxes show their outline.

  No public API change.

## 0.1.33

### Patch Changes

- 9444c45: Internal refactor: clarify DrawingML and PaperStack ownership boundaries.
  Split DrawingML inline vs anchored handling into `drawing/` helper modules,
  extract the PaperStack repagination retry loop into a testable orchestrator
  behind a host interface, and document the renderer/DOCX ownership boundaries.
  No public API or behaviour change; backed by focused DrawingML textbox
  round-trip coverage.

## 0.1.32

### Patch Changes

- bef8c9b: Fix two issues when typing in a table cell: an unrelated block (e.g. a
  small-caps masthead line) losing run styling, and the caret jumping to the
  top of the page on the re-pagination that follows.
  - The DOM read-back is a lossy inverse of the renderer (it didn't read
    `font-variant-caps` / `text-transform` / double strike-through back). A
    keystroke triggers a full-body read-back, so an UNCHANGED block was being
    re-derived and losing those run properties. The read-back now keeps a
    paragraph's previous runs verbatim unless its text actually changed, and
    also reads `smallCaps` / `caps` / `doubleStrike` back for the edited block.
  - Repagination rebuilds the paper DOM (re-rendering tables that split across
    pages), so the caret was saved as a raw `(node, offset)` that no longer
    existed after the rebuild — restore gave up and dropped the caret to the
    top. Repagination now saves/restores the caret in model terms (stable
    `data-block-id` + offset + cell address), resilient to the rebuild.

## 0.1.31

### Patch Changes

- 0648ac9: Fix caret / selection mapping inside multi-column sections and table cells,
  so undo (and any caret restore) lands where you were typing instead of
  jumping to the wrong block.

  Block elements are nested by the paginator inside papers and column tracks
  (`.paper` → `.sobree-cols` → `.sobree-col`), never as direct children of a
  content host, so the old positional walk resolved every caret in a column to
  the column wrapper. `positionMap` now locates blocks by the stable
  `data-block-id` the renderer stamps on every block element. And a position
  inside a table now carries a `cell` address (rendered row / cell /
  content-block indices) on `InlinePosition`, so a cell caret restores to the
  same cell instead of collapsing to the table boundary.

## 0.1.30

### Patch Changes

- 8a9dbf7: Expose the granular table API on `HeadlessSobree` as `headless.table` —
  the same surface as `editor.table` (insert/delete rows and columns,
  merge/unmerge cells, set cell content + properties, column width, header
  row, table properties). No-DOM peers and LLM agents can now style a cell
  or restructure a table without hand-building a whole `Table` block and
  calling `replaceBlock`. The surface is shared verbatim with the browser
  editor via the `TableHost` interface, so the two never drift, and it
  inherits the same optimistic-lock checking.
- 7569c8a: Centralize rendered-DOM lookup for plugins behind a typed `editor.renderedDocument` surface.

  Plugins previously hardcoded the renderer's private DOM selectors
  (`data-block-id`, `data-block-revision`, `ins[data-revision-author]`,
  `.sobree-comment-range`, …) to map rendered elements back to document
  concepts. That made the attribute names an undocumented inter-module
  protocol duplicated across `@sobree/block-tools` and `@sobree/review`, so a
  renderer rename silently broke plugins (AGENTS.md Rule 0).

  `@sobree/core` now exposes `editor.renderedDocument` — a typed
  `RenderedDocumentIndex` that answers "given a rendered element, what Sobree
  document concept does it represent?" and the inverse: block lookup
  (`elementForBlock` / `blockRefFromElement`), revision-mark discovery
  (`revisionMarks` / `nearestRevisionMark`), and comment-range discovery
  (`commentRanges` / `nearestCommentRange`). The protocol attribute/class
  names now live in one core module that both the renderer (writer) and the
  lookup (reader) import.

  `block-tools` and `review` were migrated onto this surface; their behaviour
  and the renderer's DOM output are unchanged (existing attributes remain for
  CSS and tooling). Third-party plugins should use `editor.renderedDocument`
  instead of querying renderer attributes directly.

- 8a9dbf7: Per-part CRDT for composite content (tables + floating textbox frames). Both
  used to ride in the Y.Doc as one opaque JSON blob — a table as a single `_ast`
  string, the floating layer as a `meta.anchoredFrames` JSON string — so any
  concurrent edit clobbered the whole table / whole frame layer (last-writer-wins).

  Now:
  - **Tables** store cell content as nested Y structure (`rows`/`cells`/`content`
    Y.Arrays, per-cell JSON props, cell paragraphs backed by `Y.Text`).
  - **Anchored frames** (textbox "pills", brochure panels, grouped drawings) each
    become their own Y.Map in dedicated `anchoredFrames` / `headerFooterFrames`
    roots, with textbox bodies reusing the same nested content codec.

  Result: concurrent edits to **different cells**, or to **different frames**,
  merge instead of clobbering; text inside a cell or frame merges char-level like
  body paragraphs. The block↔Y.Map mapping is a single recursive codec used at
  the top level and at any nesting depth. Legacy documents (whole-table `_ast`,
  `meta`-blob frames) project via a fallback and migrate to the nested shape on
  first edit — no data loss, verified by corpus-wide round-trip parity.

## 0.1.29

### Patch Changes

- 9112fa6: Route the browser `Editor` and `HeadlessSobree` through a single shared
  pure document-mutation engine, so block operations (insert / replace /
  delete, and the read-back merge that preserves block-level formatting)
  behave identically whether you drive the DOM editor or the headless one.
  Backed by browser/headless parity tests. Internal refactor — no public
  API changes.

## 0.1.28

### Patch Changes

- 6036711: Fix content loss when editing inside a multi-column section.

  A multi-column section is laid out by restructuring its blocks into
  per-page column tracks (`.sobree-cols` > `.sobree-col`) for the snaking
  flow. The DOM→AST read-back had no case for that layout wrapper, so on any
  edit it serialised the entire column container as a single merged
  paragraph — collapsing the section's paragraphs and dropping their
  structure (a two-column body of four paragraphs became one). Undo masked
  it; redo restored the corruption, so insert/undo/redo degraded the
  document.

  The read-back now un-wraps `.sobree-cols` — the exact inverse of the
  render-side flow — recursing into each `.sobree-col` track in document
  order (blocks move whole, never split across columns). Editing a column
  now round-trips the section's blocks intact.

- 623e1cf: Stop body edits from silently stripping block-level formatting.

  The contentEditable DOM is a lossy projection of the document: it carries
  run text and inline marks, but not block-level properties — paragraph
  spacing / indent / borders, table style-id / look / cell shading,
  section-break targets. The editor re-derived the whole AST from the DOM on
  every edit, so each keystroke quietly dropped those properties; the live
  DOM hid the loss, but the next re-render from the model (undo, redo, or a
  remote update) repainted the degraded document — a styled table lost its
  banded rows, a spaced layout collapsed, a one-page doc blew up across
  pages.

  The read-back now matches each re-read block to its previous AST block by
  stable id (the renderer's `data-block-id`) and overlays only the re-read
  content, so block properties survive — across plain typing AND structural
  edits (Enter / Backspace / paste / reorder), where positional matching
  can't. After a structural shift the live block ids are re-stamped so a
  subsequent un-rendered edit still matches by id instead of re-deriving.
  Editing a richly-formatted document and undoing / redoing now preserves
  every block's formatting.

- 623e1cf: Fix a multi-column / multi-section document exploding into one page per
  section on undo/redo.

  The DOM→AST read-back stamped every section break with `toSectionIndex: 0`.
  The renderer reads a break's page-break-vs-continuous behaviour from
  `sections[toSectionIndex]`, so on the next re-render (undo, redo, or a
  remote update) every continuous section break resolved to section 0 (which
  defaults to a forced page break) and split the document — a one-page
  field-almanac with two continuous section breaks blew up to three pages,
  its two-column body torn apart. The live edit hid it because the DOM isn't
  rebuilt on a keystroke; redo, which re-renders from the Y.Doc, exposed it.

  The read-back now reconstructs each break's real target index by counting
  breaks in document order (the Nth break transitions to section N, matching
  the renderer's order-based section assignment).

## 0.1.27

### Patch Changes

- 4d2a54f: Render multi-panel brochures (e.g. a trifold) as the right number of pages,
  with their positioned text panels on the correct page.

  Three connected fixes:
  - **Multi-column textboxes are positioned panels, not flow content.** A
    column-anchored textbox in a multi-column section is now kept as an
    anchored frame instead of being lifted into body flow (which stacked a
    2D panel grid into one snaking column). Single-column sections keep the
    flow treatment.
  - **A body-empty page that anchors a frame no longer collapses.** A
    brochure panel page carries an absolute overlay even when its body flow
    is empty, so it survives trailing/middle empty-page collapse.
  - **An empty page-break paragraph stays on its page and breaks after.** Its
    break now defers to the next block with content _or_ an anchored frame
    (a float-only page is still a page), so a leading page break no longer
    pushes the whole document onto page 2.

  A trifold whose entire design lives in two full-page background images plus
  positioned panels now renders as two pages matching Word, instead of one
  overlapping page. No layout change to other documents.

## 0.1.26

### Patch Changes

- dbe703d: Render anchored drawings in documents that have no header or footer.

  The paper stack gated its body floating-layer paint on the header/footer
  "rich zones" context, so a document with floating drawings but no
  header/footer silently dropped **all** of its anchored content —
  full-page background images, watermarks, shapes, and text boxes. (A
  trifold brochure whose entire visual design lives in two full-page
  background images rendered as blank text columns.)

  Anchored frames are body content, orthogonal to header/footer zones. The
  floating layer now carries its own render dependencies (`rawParts` /
  `numbering` / `styles`), pulled from the document, and paints whenever
  there are frames — independent of whether the document has rich zones.

## 0.1.25

### Patch Changes

- 031d38a: Fix a textbox frame's text shrinking to the default font (and the font
  family corrupting) when you type into it.
  - **Font no longer survives at the run level alone.** A textbox frame
    carries its font on the runs, with no named style to fall back on — so
    when a keystroke lands in a bare text node (browsers do this at span
    boundaries), or a select-all-retype replaces every styled span with one
    unstyled node, the runs lose their font and the next repaint renders the
    whole line at the default tiny size. The frame read-back now promotes
    each paragraph's rendered base font to `ParagraphProperties.runDefaults`
    — a paragraph-level default the renderer already honours — read from the
    `<p>` element's own inline font, which the browser preserves through
    these edits. The font now survives even when every run loses its inline
    styling. Body flow is unaffected: its runs stay style-linked.
  - **Font-family mangled.** The serializer stripped quotes from the whole
    `font-family` value before splitting on commas, leaving a stray quote on
    the first name (`Myriad Pro Cond'`) that failed to round-trip. It now
    splits first, then strips quotes.
  - **Undo/redo lost the caret in a frame.** A frame's contentEditable body
    isn't a body registry block, so the `Selection` model couldn't address it
    and undo skipped the cursor restore — the rebuilt overlay then dropped
    focus to `<body>`, and the next `Cmd+Z` didn't route until you clicked
    back in. Frame selections are now first-class in the undo machinery, with
    the same cursor behaviour you get in the body and in Word/Docs:
    - **Undo lands where the edit began, redo where it ended.** Each undo step
      stashes both the pre-edit selection (captured at `beforeinput`, before
      the DOM mutates) and the post-edit one; undo restores the former, redo
      the latter. A coalesced typing burst keeps its original start but
      extends its end, so redo lands at the tail of the whole burst.
    - **Replacing a selection reselects it on undo.** Frame selections are
      captured as a `{ start, end }` character span, not just a caret, so
      undoing a type-over restores the original highlight.
    - Focus returns to the frame even if it had moved elsewhere first, and the
      caret/range clamps cleanly when an undo reverts to shorter text.

    The body's own undo cursor behaviour is unchanged.

- 031d38a: Make undo of textbox-frame edits granular per box. Editing two different
  text boxes in quick succession and pressing undo reverted **both** in one
  step, because `Y.UndoManager`'s capture window coalesced them. Now the
  editor closes the undo-capture group whenever the caret moves to a
  different editing context — another frame, or between a frame and the
  body — so each box's edit is its own undo step, matching Word. Continuous
  typing within one box still coalesces into a single undo as before.

  (Click-to-place-caret and rapid multi-box editing were already correct on
  0.1.24 — native `contentEditable` handles caret placement, and the
  `liveFrameEdit` repaint guard keeps rapid cross-box edits from reverting.)

## 0.1.24

### Patch Changes

- df4e9bb: Make floating text boxes editable. Anchored textbox frames (a flyer's
  headings, call-outs, contact block) were a display-only overlay; you
  could see them but not click in and type. Now each textbox frame is an
  editable island in edit mode — click in, type, and the edit reads back
  into `anchoredFrames[id].content.body` and persists to the Y.Doc.
  - `anchorLayer` takes an `editable` flag (threaded from the stack's read
    mode): textbox frames become `contentEditable` with `pointer-events`
    re-enabled and a `data-anchor-textbox` marker. Pictures, shapes, and
    groups stay inert.
  - The editor routes an `input` whose caret is inside a frame to a frame
    read-back (`serializeHostsToDocument` per frame) instead of the body
    read-back, and skips the stack repaint while a frame is focused so the
    caret survives continuous typing. Read mode repaints the overlay inert.
  - Formatting shortcuts work inside frames: when the caret is in a frame,
    the mark commands (`mark.toggle.bold` / italic / underline / strike /
    super- / subscript — Cmd+B/I/U etc.) apply natively to the frame's
    selection, and the read-back's inline serializer maps the resulting
    tags back to run properties.
  - Undo/redo of a frame edit now reverts the frame's DOM, not just the AST:
    the change payload carries `liveFrameEdit` so the host skips the overlay
    repaint only for a live keystroke (caret-preserving) and always repaints
    on undo/redo and remote (Y.Doc) changes, which are AST-driven.

  Local editing only for now — frame bodies still mirror to the Y.Doc as a
  single meta blob, so granular/collaborative per-box editing is a
  follow-up. Selection polish (caret placement on click, cross-box undo)
  also lands separately.

## 0.1.23

### Patch Changes

- aff3052: Fix page margins: sub-millimetre precision, and frame vertical anchoring
  that matches Word's header reserve.

  Two issues made the marketing flyer's margins drift from Word:
  - **Left/right uneven.** `sectionToPageSetup` rounded each margin twips→mm
    with `Math.round`, so Word's 0.5" margin (720 twips = exactly 12.7mm)
    became 13mm — shifting margin-anchored content 0.3mm right (13mm left
    vs 12.4mm right) and breaking round-trip (13mm exports as 737 twips).
    Margins now keep two decimals (finer than a twip), so they display
    cleanly and round-trip losslessly.
  - **Bottom content too high.** A `verticalFrom="margin"` body frame (the
    flyer's contact email) was resolved against the nominal top margin, but
    Word/LibreOffice measure it from the top of the text area — which the
    header reserve pushes ~0.2in below the nominal margin. The email sat
    bunched against the phone line above it. Body margin-anchored frames now
    share the header-cleared origin used by paragraph-anchored frames, so
    they land where Word draws them. (The top margin is legitimately larger
    than the bottom here — Word reserves the empty header line — and Sobree
    already matched that; only the margin-anchored frame was off.)

## 0.1.22

### Patch Changes

- 9de2ef6: Fall back missing sans-serif fonts to a sans-serif generic, not serif.

  When a document's font isn't installed on the rendering host, the CSS
  `font-family` chain decides the substitute. Sans-serif families that
  weren't in the curated table (Myriad Pro, Open Sans, Segoe UI, Lato,
  Montserrat, Roboto, Source Sans Pro, Trebuchet MS, Century Gothic) hit
  the unknown-font default, which ends in `serif` — so an Adobe-templated
  flyer's Myriad Pro headings rendered in Times while Word, which
  substitutes a missing sans with another sans, showed them sans-serif.

  Add curated, metric-compatible fallback chains for those families, each
  ending in `sans-serif`. The unknown-font default still ends in `serif`
  (correct for an unknown serif face, which Word substitutes with Times).

## 0.1.21

### Patch Changes

- 8c89207: Keep page-positioned text boxes as floating frames instead of flattening
  them into the body — fixing flyer-style layouts that exploded into many
  pages.

  `flowDisplacingTextboxes` rewrites a displacing anchored text box into
  ordinary body blocks so tall framed prose can paginate (it would
  otherwise clip at the page bottom as a fixed overlay). That conversion is
  only correct when the box belongs to the text flow. A poster/flyer lays
  its headings and call-outs out as an absolute grid of boxes positioned
  relative to the page margin; flattening those stacked every box into a
  single column and overflowed the page many times over.

  The flow conversion now requires the box to be anchored horizontally
  relative to the text **column** — the flow's own coordinate system. A box
  positioned relative to the page **margin** or **page** is an absolute
  layout element and stays a positioned overlay, rendered through the same
  canonical block renderer as the body. Vertical anchoring no longer decides
  this on its own.

  Also: render floating legacy-VML objects (`<w:pict>` / `<w:object>` with a
  `position:absolute` style — full-page watermarks and decorative
  backgrounds) as picture frames in the floating overlay instead of inline
  images. An inline watermark in a header ballooned the header's flow height,
  and the body's overflow-clearance then pushed every paragraph-anchored
  frame off the page. Floating VML now parses into the same `AnchoredFrame`
  model as DrawingML anchors (behind-text when its `z-index` is negative)
  and routes through the existing header/footer floating layers, contributing
  zero flow height. Inline VML images (no `position:absolute`) are untouched.

## 0.1.20

### Patch Changes

- c616398: Fix a table being hoisted to the front of the first page (its inline
  images appearing above the document title).

  Tables paginate per row: each `<tr>` becomes a box, and `distributePages`
  rebuilds per-page table clones. The iterative repagination loop can leave
  a table with multiple `<thead>` / `<tbody>` sections (a clone's section
  landing beside the source's). `tableRowBoxes` walked only the FIRST
  section of each kind (`querySelector`), so rows in the extra sections were
  never emitted as boxes — never paginated, never moved — and the source
  table husk that still held them lingered as an orphan, ending up at the
  front of the first paper. It now walks every section (`querySelectorAll`),
  so every row is distributed exactly once and no husk is left behind.

## 0.1.19

### Patch Changes

- f293f79: Render heading outline numbers ("1", "1.1", "1.2", "2") on headings whose
  paragraph style links a numbering definition (`<w:numPr>` on a heading
  style) — previously dropped, so numbered headings imported as plain text.
  - The style importer now reads a style's `<w:numPr>` into a new
    `NamedStyle.numbering` field.
  - A renderer pass walks the body in document order maintaining a counter
    per outline level (with per-level reset), formats each number from the
    numbering definition's `lvlText` + `numFmt` (decimal, roman, letter),
    and stamps it as a `data-outline-number` marker painted via `::before`
    — so the number stays out of the editable text and selection.

  Scoped to heading styles (the style's basedOn chain reaches a built-in
  `HeadingN`), so style-linked _lists_ are not mis-numbered.

- b4b5a1f: Stop a mid-paragraph `<w:lastRenderedPageBreak/>` hint from forcing the
  whole paragraph onto a new page.

  Word records a layout hint at the exact run position where a page broke
  last time. A hint at a paragraph's START is a real boundary, but a hint
  in the MIDDLE marks where that paragraph's own lines wrapped to the next
  page. The importer treated any hint in the paragraph as
  `pageBreakBefore`, so a paragraph that should fill the bottom of a page
  and continue overleaf was instead shoved entirely to the next page —
  leaving the previous page half-empty and inflating the page count. It now
  honours only a _leading_ hint; mid-paragraph hints are left to the line
  paginator, which already splits a paragraph across a page boundary.

- 2d7f19d: Fix header/footer `PAGE` / `NUMPAGES` fields that carry a formatting
  switch (`PAGE \* MERGEFORMAT`, `NUMPAGES \* Arabic`) rendering a stale
  cached value on every page instead of the live page number.

  The field-instruction matching was exact (`instruction === "PAGE"`), so
  Word's near-universal `\* MERGEFORMAT` switch made it miss and the cached
  number leaked through. Recognition now matches the field TYPE (the first
  token of the instruction) via a shared `fieldType()` helper, applied
  consistently across the three places that resolve page fields (the
  per-page zone substitution, the header/footer importer, and the
  page-setup bridge).

- 13498fe: Resolve two paragraph-style cascade gaps that made documents render
  unlike Word:
  - **Style-level first-line / hanging indent.** The style reader only
    honoured `<w:ind w:left>` / `w:right`, so a body style carrying a
    first-line indent (a very common pattern) was dropped and its
    paragraphs rendered flush. It now reads `w:firstLine` / `w:hanging`
    (and the `w:start` / `w:end` aliases) too.
  - **`color="auto"` overrides.** A style that set `color="auto"` had it
    silently dropped, so a heading style based on the built-in blue
    `Heading1` inherited the blue instead of resetting to automatic
    (black). `auto` is now kept and rendered as `currentColor`, so it
    correctly overrides an inherited colour.

## 0.1.18

### Patch Changes

- a3b107a: Multi-column sections now **snake across pages**. Previously a section with
  `<w:cols>` was laid out as one monolithic, single-page block — equal-width
  columns relied on CSS `column-count`, which cannot fragment across the
  editor's fixed-height page boxes, so anything taller than one page was
  clipped. A multi-page two-column document rendered as a single overflowing
  page.

  `flowColumnSections` (formerly the unequal-only `flowUnequalColumnSections`)
  now owns the whole 2-D layout for **both** equal- and unequal-width
  sections: it flows content in newspaper order — fill column 0 to the page
  bottom, then column 1, then continue on the next page — emitting one
  page-sized column wrapper per page. The paginator stays column-agnostic and
  simply places each wrapper, so columns snake from page to page. Interior
  pages are filled; the final page is balanced (Word's "balance columns at
  section end"), which keeps single-page sections byte-identical to before.

## 0.1.17

### Patch Changes

- 16a2f20: Render (and, where needed, import) several formatting properties that were
  previously dropped, so documents that use them — and the builder/edit-op
  API that can set them — now display correctly:
  - **First-line / hanging paragraph indent** (`<w:ind w:firstLine>` /
    `w:hanging`) → CSS `text-indent` — common in prose.
  - **Small caps** (`<w:smallCaps>`) → `font-variant-caps: small-caps`.
  - **Double strikethrough** (`<w:dstrike>`) → double line-through.
  - **Run-level shading** (`<w:shd w:fill>` on a run) → background fill.
  - **Hidden text** (`<w:vanish/>`) — hidden by default (print-faithful);
    `showHiddenText` constructor option + `setShowHiddenText(show)` runtime
    toggle reveals it (dotted underline) for editing.
  - **Table width + alignment** (`<w:tblW w:type="dxa">` → `widthTwips`,
    `<w:jc>` → `alignment`) — now imported and rendered (table width + auto-
    margin centring / right-align).

  Verified against the LibreOffice corpus oracle — all entries within
  baseline tolerance (fidelity improvements, not regressions).

## 0.1.16

### Patch Changes

- 3af7242: Add numbering / list-definition support: builders
  (`numberingDefinition`, `numberingLevel`, plus `bulletDefinition` /
  `orderedDefinition` convenience helpers) and the `editor.numbering` edit
  operation (`define` / `update` / `remove`) for the `NumberingDefinition`s
  in `SobreeDocument.numbering`.

  Pointing a paragraph at a list is already `applyBlockProperties(refs, {
numbering: { numId, level } })`; this manages the list-format definitions
  those ids resolve to. Mirrored on HeadlessSobree (`defineNumbering` /
  `updateNumbering` / `removeNumbering`) with Y.Doc parity.

- 2fd2233: Add `editor.sections.setProperties(index, patch)` — a targeted,
  undo-integrated edit operation for a section's page geometry (size,
  margins), columns, header/footer references, and vertical alignment.
  Previously these could only be changed by replacing the whole document.

  Section ops are grouped under a new `editor.sections` sub-object
  (mirroring `editor.table`) so the Editor facade stays thin as the edit-op
  surface grows. `pageSize` / `pageMargins` are field-merged (a partial — e.g.
  just `orientation` or `topTwips` — stays valid); other fields replace
  wholesale, and an explicit `undefined` clears an optional one. The headless
  peer exposes the same change as `applySectionProperties` for Y.Doc parity.
  The new `SectionPropertiesPatch` type is exported.

- b11897b: Add `editor.styles` — define, update, and remove the named-style
  definitions (`SobreeDocument.styles`) content resolves through. Applying a
  `styleId` to content already works (`applyBlockProperties` /
  `applyRunProperties`); this is the complementary surface for the style
  definitions themselves.

  ```ts
  editor.styles.define(
    namedStyle("Caption", { runDefaults: { italic: true } }),
  );
  editor.styles.update("Heading1", { runDefaults: { color: "#1A5276" } });
  editor.styles.remove("Caption");
  ```

  Grouped under the `editor.styles` sub-object (mirrors `editor.table` /
  `editor.sections`). `update` replaces each present field wholesale and
  clears an optional one on explicit `undefined`; required `type` /
  `displayName` are never cleared. Mirrored on HeadlessSobree
  (`defineStyle` / `updateStyle` / `removeStyle`) with Y.Doc parity. New
  `NamedStylePatch` type exported.

## 0.1.15

### Patch Changes

- 26988fb: Expand the AST builder layer so structured content can be constructed
  programmatically without hand-written object literals, and reorganise the
  builders into a cohesive `doc/builders/` module (import path unchanged).

  New builders: `table` / `tableRow` / `tableCell` (with shading, borders,
  gridSpan, vMerge, vAlign), `hyperlink`, `field`, `tab`, `columnBreak`,
  `image`, `footnoteRef`, `commentRef`, `sectionBreak`, and `namedStyle`.
  They follow one convention — content positional, optional formatting in a
  trailing `properties` argument (or a single options object for many-field
  nodes), native OOXML units. Existing builders are unchanged.

## 0.1.14

### Patch Changes

- 73cdf48: Fix vertical height drift from two compensating defaults, so documents
  that specify no font size render at the correct height (and one-page
  content stops spilling onto a second page).
  - **Default run font size is now 10pt** (the OOXML application default),
    not 11pt. 11pt only applies when a document's `<w:docDefaults>`
    explicitly sets `sz=22` (the `Normal.dotm` template value); a document
    that specifies no size anywhere renders at 10pt in both Word and
    LibreOffice. Sobree's 11pt last-resort baseline over-sized every line
    of such documents by 10%.
  - **Calibri now uses the uniform 1.15 natural leading.** The earlier 1.05
    special-case was a mis-calibration that compensated for the 11pt bug
    (11 × 1.05 happened to equal the true 10 × 1.15 for `line=360`). With
    the size corrected, the genuine 1.15 leading applies to every font.

  Net effect across the corpus is a broad fidelity improvement (e.g.
  complex-multipage line drift dropped ~80%), with no regressions.
  Documents that explicitly set a font size, and new content created in the
  editor, are unaffected.

- 6392789: fix(table): resolve table-style conditional formatting (shading, banding, grid)

  Tables that get their appearance from a `<w:style w:type="table">` rather
  than direct cell formatting rendered flat — no header fill, no row banding,
  no grid lines. The importer dropped table styles entirely and the renderer
  only honoured a cell's own `<w:shd>` / `<w:tblBorders>`, so a document whose
  header colour and gridlines live in the style (the common case for Word's
  built-in and theme table styles) lost them on import.

  Now the full table-style cascade resolves per cell, per ECMA-376 §17.7.6:
  - Parse `<w:style w:type="table">` — base `<w:tblBorders>` + band sizes,
    whole-table `<w:tcPr>` shading, and every `<w:tblStylePr>` conditional
    region (`firstRow`/`lastRow`/`firstCol`/`lastCol`, row/column banding,
    corner cells) into `NamedStyle.tableStyle`, merged up the `basedOn` chain.
  - Read `<w:tblLook>` (which conditional formats are active, with the
    `noHBand`/`noVBand` → banding-on inversion) and per-cell `<w:tcBorders>`.
  - Resolve each cell's shading + border overrides at render time in
    precedence order (whole-table → banding → first/last column → first/last
    row → corner cells), with direct cell formatting still winning, and band
    ranges correctly excluding the first/last row/column when those are active.

  The table style's base borders now also draw the grid when the table
  declares none of its own. Existing tables (direct `<w:shd>`, `TableGrid`,
  explicit-none borders) are unchanged.

  Two related border/spacing fidelity fixes ride along:
  - **Inside vs. outer borders are now distinct.** Cell borders are drawn
    per edge by position instead of via a uniform CSS `border` on every
    cell, so a style that declares only `insideH`/`insideV` (interior
    gridlines) no longer paints a perimeter frame the document never asked
    for. Fully-bordered tables (`TableGrid`, explicit four-sides + inside)
    render the identical grid as before.
  - **Cell padding (`<w:tblCellMar>` / `<w:tcMar>`) is honoured.** The
    table's (or style's) default cell margins now apply as cell padding, so
    cells get their authored breathing room instead of sitting flush against
    the gridlines.

## 0.1.13

### Patch Changes

- 6887618: Make the optional version badge legible on any background — render it as
  a pill with its own background + shadow, so bare grey text no longer
  vanishes where the badge overlaps a dark region.

## 0.1.12

### Patch Changes

- 90a257b: More DOCX paragraph-import fidelity fixes:
  - **`Title`-styled paragraphs** keep their own style instead of being
    re-styled as `Heading1` — so a document title renders in its authored
    display font/size, not the heading font.
  - **`<w:numId w:val="0">`** is honoured as OOXML's "no numbering"
    sentinel (it cancels a list inherited from the paragraph style), rather
    than rendered as a stray ordered-list marker that over-printed the text
    and forced a phantom indent.

## 0.1.11

### Patch Changes

- 926d1a8: Add an optional version badge. Pass `versionBadge: true` to
  `createSobree` (or `new Sobree`) — off by default — to float a small,
  greyed, non-interactive `@sobree/core v<x.y.z>` label at the
  bottom-centre of the screen. It's a debug aid for confirming which
  renderer build is actually live (e.g. past a stale CDN / browser cache
  after a deploy) and has no other behaviour.

  Also exports `VERSION`, the published `@sobree/core` version string,
  baked in from `package.json` at build time.

## 0.1.10

### Patch Changes

- d321700: Rendering-fidelity fixes for complex DOCX layouts:
  - **Unequal multi-column sections** (`<w:cols w:equalWidth="0">`) render
    with their per-column widths, and a section with no column break is
    balanced like Word (equal column heights) instead of packing the first
    column to the page bottom.
  - **Anchored shape groups** honour their child-coordinate origin
    (`<a:chOff>`), so grouped drawings (e.g. logos) no longer render
    shifted from where Word places them.
  - **Custom-geometry shapes** (`<a:custGeom>` — logos, wordmarks, bespoke
    cuts) render as SVG paths instead of a fallback rectangle.
  - **`lineRule="exact"` line spacing** is honoured.
  - A paragraph style with no `basedOn` inherits **DocDefaults** rather
    than `Normal`.
  - Pagination and column balancing **re-run once embedded web fonts
    finish loading**, so a cold reload no longer mis-measures and
    mis-places content.

  Also internal-only: the source tree is now Biome-clean and gated, and
  the `Editor` constructor was decomposed into focused modules. No public
  API changes.

## 0.1.9

### Patch Changes

- bbbaef4: Pagination: a tall table row whose height comes from a non-paragraph
  cell (e.g. a bulleted list) is now measured by its tallest cell, so it
  splits across the page boundary instead of overflowing the page. The
  row's pagination boxes are made to sum to the row's true rendered
  height, so the paginator can never under-measure a row and run it past
  the bottom margin.

## 0.1.8

### Patch Changes

- 2ea12e8: Deliberate public API surface. 28 leaked internals are no longer
  exported (the granular Y.Doc schema keys and Run↔Delta conversion,
  parts-GC, pageSetup-bridge and zone-template internals) — the blessed
  Y.Doc wire contract is `seedYDoc` / `projectYDoc` /
  `applyDocumentToYDoc`. Breaking only for imports of those internals;
  no published consumer used them. Everything kept is now documented:
  new API pages for presence, zone editing, page setup, and the Y.Doc
  wire API, plus expanded editor/table/marks/events/options docs across
  the existing pages. A docs-coverage gate now enforces that new public
  exports ship documented.

## 0.1.7

### Patch Changes

- 072d31a: Crisp text at any zoom: the viewport now uses two-phase rendering.
  While a gesture is live the stage stays on a composited layer (fast but
  soft); 180ms after input settles the compositor re-rasterises at the
  effective scale, so text at high zoom is as sharp as a natively-sized
  layout. Gesture handling is also split into dedicated wheel/touch
  controllers with unit tests.

## 0.1.6

### Patch Changes

- 35f46ff: Mobile touch support in the embed viewport: one-finger drag pans (with
  a tap slop so caret placement still works), two-finger pinch zooms
  anchored at the finger midpoint. Previously `touch-action: none` left
  touch devices unable to scroll or zoom at all.

## 0.1.5

### Patch Changes

- 985e472: Zoom never changes layout: the viewport's layout-side zoom tiers are
  retired — zooming is now a pure `transform: scale`. Previously the page
  re-laid-out at quantised CSS `zoom` tiers, and because browsers scale
  font metrics and the page's mm-derived width through different rounding
  paths, text rewrapped and pagination shifted at tier flips. Line and
  page breaks are now identical at every zoom level. The tier API
  (`onRenderTierChange`, `getRenderTier`) remains for compatibility and
  always reports tier 1.

## 0.1.4

### Patch Changes

- 7bddb71: Rendering and pagination fidelity:
  - Behind-text anchored frames (`behindDoc="1"` — page-background shapes,
    watermarks) paint in a dedicated layer below the body text; previously
    they painted on top of it (visible once theme-colour fills resolved,
    blanking entire pages).
  - Multi-level lists render each item at its own level: indent, marker
    glyph, marker box width, and marker formatting per `ilvl` (was: every
    item flattened to one level).
  - The paginator counts real inter-item spacing in lists; spaced bullet
    lists no longer over-pack pages and run content through the bottom
    margin.
  - Bare inline `<wps:wsp>` shapes (coloured rectangles with no group or
    textbox) render as inline frames — including inside table cells.
  - Runs inside run-level `<w:sdt>` content controls import (previously
    dropped); Wingdings 3 `0xF07D` maps to a right-pointing triangle.

## 0.1.3

### Patch Changes

- 0d62712: Word-fidelity and losslessness release:
  - Text wraps around floating images (`wrapSquare`/`wrapTight`/`wrapThrough`
    → CSS floats with `distT/B/L/R` clearance), across paragraphs (one
    block formatting context per page body).
  - Bullet lists no longer import as numbered (`numStyleLink` resolution);
    faithful hanging-marker geometry (marker at `left − hanging`, text at
    `left`); markers render their own colour / font / size.
  - Heading style ids canonicalise so heading colour/caps resolve; run
    character styles (`<w:rStyle>`) apply; paragraph borders read from
    styles; DrawingML theme colours (`<a:schemeClr>` + transforms) resolve.
  - Font FACE names ("Helvetica Neue Light") resolve to family + weight;
    HYPERLINK fields render as styled hyperlinks; header/footer body
    clearance matches Word's reservation rule.
  - Losslessness hardening: the Y.Doc transport carries runs structurally
    (no field whitelist; footnote/comment refs and float/anchor drawing
    fields now survive reloads), locked by a corpus-wide parity invariant;
    export emits `word/numbering.xml` (lists survive open → save), locked
    by a corpus-wide export-fixpoint invariant.

## 0.1.2

### Patch Changes

- 38cfb11: Fix two DOCX import/render bugs surfaced by real-world CVs:
  - Paragraph styles whose id contains a space (e.g. `"Contact Information"`)
    no longer crash the renderer. The style id is carried in a
    `data-style-id` attribute instead of a CSS class, which also makes the
    style round-trip lossless (the old class lowercased and mangled
    multi-word ids).
  - `<w:pageBreakBefore>` now honours its `w:val`. It is a `CT_OnOff`
    toggle, and Word writes the explicit-off form (`w:val="0"`) in
    DocDefaults / styles; reading it by presence alone added a page break
    before every paragraph (a 2-page CV rendered as 32).

## 0.1.1

### Patch Changes

- Ship dist-only `exports` via `publishConfig.exports`. The `development`
  condition (→ `src`, used for workspace HMR/typecheck) was shipping in
  the published package, where `src` is absent — breaking consumers'
  `vite dev` ("Failed to resolve entry"). The published `exports` is now
  clean dist-only; the source/workspace resolution is unchanged.
