# v2 handoff

Branch: v2-dsh-printing
Base: 15dfbd9 (main at the branch point)
Code head: 4343056 (32 commits)
Post-merge: 50e7cee (settings order), 71a07ac (local ignore rules)
Merged: 02c0344 (v2-dsh-printing into main, 2026-11-15)
Pushed: origin/main on 2026-11-15
Date: 2026-11-15
Design: docs/DESIGN.md
Verification: docs/V2-VERIFICATION.md
S1 evidence: docs/S1-CHECKLIST.md

## What shipped

- DSH client printing: an ephemeral loopback asset server, a print job per
  export, a leased webview in the DSH client, printToPDF with Host-built
  options, and an atomic finish. The browser fallback remains for the Web GUI
  and installs without a Desktop client.
- Page model: pdf.page.size/marginMm/fontSize/landscape, preset page metadata,
  and the precedence row defaults < front matter < request. Margins come from
  the final @page box; the gongwen 37/26/35/28 mm box survives.
- Print options: centered page numbers on every page, header and footer
  templates with {page}/{total}/{title}/{author}/{date}, an inert template on
  the unconfigured side so Chromium cannot add its own header/footer, PDF
  outline on by default, and pdf.outline as a recognized key.
- Renderer: heading ids md2pdf-h-<slug> with collision-free suffixes, a
  clickable h1-h3 contents page, an explicit page-break comment, and the paper
  title block for the paper preset. Front matter lang selects the language.
- DSH preview and font diagnostics, centered page numbers, and the agent print
  broker: md2pdf_export waits 10 s for a client, routes the job through the
  same client printer, and falls back only for failures that cannot have
  written the target.
- Finish write lease: a commit takes a finishing lease before the first await;
  external fail is refused and the deadline sweep skips a live write. A stuck
  write expires after 30 s.
- Settings: engine status with Refresh and Test print, page settings saved to
  the preset, one-off document overrides for this window (page, header, footer,
  page numbers, contents), font table, diagnostics with Copy JSON, and preset
  export/import/history.
- Preset bundles: version 2 JSON with every preset's stylesheet, page metadata,
  description, and the selection; import validates all entries before writing,
  reports conflicts, and replaces only after confirmation. History keeps the
  last 20 stylesheets per preset under MD2PDF_HOME/history/<id>/.
- Test print: a fixed page under MD2PDF_HOME/test-print, printed through the
  configured engine; no workspace write.

## Automatic verification

Thirteen suites, green on Node 26.13.1 and Node 24.21.0 at 4343056:

    203 render / 80 document config / 131 print options / 116 presets
     25 previews / 70 dsh preview / 5 printer / 42 print server
     80 print jobs / 139 export / 95 after export / 294 broker / 107 client UI

list-audit: failures: builtin=0 markdown(old)=0 gfm+math=0.
node --check passes on every changed JS file; git diff --check is clean.

Windows 10 reports 136/136 for export because the account lacks the file-symlink
privilege; three symlink assertions skip. The other twelve suites match.

## S1 result (2026-11-14)

- Windows: PASS. DSH export (gongwen) 4 pages, A4, 332,192 bytes, fonts
  FangSong/KaiTi/STZhongsong/SimHei; file-busy verified; no new Edge/Chrome
  child process.
- macOS: PASS with one accepted exception. DSH export 4 pages, A4, fonts
  STFangsong/STKaiti/Songti; pages 1, 2 and 4 start at 32.68-34.24 mm instead of
  37 mm because of the Mac STFangsong Type3 glyph box. The user accepted the
  3.8 mm deviation on 2026-11-14.
- Details and exact output: docs/S1-CHECKLIST.md.

## S2 result (2026-11-15, macOS)

Seven print cases ran through `md2pdf_export` after a DSH restart:

- gongwen: 4 pages, A4, left/right 28.05/25.74 mm, STFangsong/STKaiti
  embedded, page numbers centered, 9 outline entries. PASS.
- page numbers only, footer only, contents, paper fields, explicit page break:
  PASS.
- header only: PASS after the fix; the header now starts at 18 mm.
- test print: PASS; one A4 page at MD2PDF_HOME/test-print/test-print.pdf,
  224,171 bytes, Tagged yes, engine and path shown.
- viewer: PASS; a sidebar export of README.md opened in the right-sidebar
  preview (user report).

- browser engine: PASS; md2pdf_export returned engine browser in 1.38 s and
  wrote a 2-page PDF through Edge without a client lease.
- cancellation: PASS; the run deadline cancelled a 670-page export. The old
  27,322-byte PDF stayed unchanged, no staging file appeared, and a 15 s
  follow-up found no late write.
- client disconnect: PASS; SIGSTOP on both DSH renderers for 130 s made the
  670-page export time out. The old PDF stayed, and no staging file appeared.

The first run at 9bd167f found two defects. Chromium only builds the PDF
outline when generateTaggedPDF is on, and the header template started at the
paper edge. Both are fixed at 4343056 and re-verified.

## Windows result (2026-11-15)

Windows 10 Pro 22H2 (19045.6466), DSH 0.2.2-rc.3, Node v26.13.1, repo
`D:\Liu\Desktop\test-md2pdf\dsh-md2pdf-win`, `printEngine: dsh`.

- Thirteen suites: twelve counts match macOS. Export is 136/136 because the
  account lacks the file-symlink privilege; three symlink assertions skip.
- Seven DSH exports returned `engine: dsh`, `generator: builtin`. gongwen is 4
  pages, A4, with FangSong/KaiTi/SimSun and a 9-entry outline; toc is 2 pages
  with 3 links for its 3 headings; paper is 1 page; pagebreak is 2 pages.
- Test print: 1 page A4, 119,108 bytes, outline and structure tree present.
- Locked target: `file-busy`; the 26,232-byte PDF stayed unchanged (hash
  C5B1E8DE...); no staging file. The lock was held in a workspace copy because
  the agent sandbox denied writes outside it.
- Browser fallback: 2-page PDF through Edge; no headers or footers configured.
- Visual checks: 8/8 confirmed by the user.
- Full report: docs/WINDOWS-REPORT-2026-11-15.md.

The report notes three non-failures: the TOC fixture has three headings, the
`/Dest [` counter does not count named destinations, and export-check skips the
symlink cases on Windows.

## Verification status

- S1: PASS on macOS and Windows. The Mac STFangsong 3.8 mm deviation is
  accepted.
- S2: 8/8 on macOS; the Windows equivalents pass.
- S3: plain tool export, browser engine, client disconnect, and cancellation
  pass. The two-window case cannot run on either install; the busy-claim rule
  is covered by the print-jobs suite.
- S4: 4/4.
- Windows matrix: PASS.
- No functional gate remains open. The two-window case is the only unrun check,
  and it is an install limitation.

## Deferred and out of scope

- Cover page, full red-head template, watermark.
- Contents page numbers, figure and table cross references.
- Batch export, watch mode, session/book/workspace level styles.
- Complex @page forms (:first, :left, named pages, margin-top and friends).
- A per-tab document override form. The shipped form applies to this window's
  later exports; the source file and the preset never change.
- Existing preset CSS files are not upgraded. Shipped preset CSS reaches new or
  restored presets; structural resets still apply to old ones.
- The browser fallback cannot print headers, footers, page numbers, or an
  outline, and returns no warnings. It also does not run the afterExport action.
- jobTimeoutMs and allowRemoteImages are listed in the design config table but
  are not wired in v2: the job deadline stays 120 s and remote images stay
  blocked by the CSP.
- A bundle is bounded at 16 MiB, which covers every preset at the 512 KiB
  stylesheet cap up to 32 presets; a larger library exceeds the route cap.

## Review trail

Per-task reviews and fix rounds are in .superpowers/sdd/PLAN/ (local-only):
task-7-review.md, task-8-review.md, task-9-review.md, and the task reports.

The whole-branch final review over 15dfbd9..3e7bed7 found 0 Critical and 4
Important findings; all four are fixed at the head:

- Windows system open: explorer.exe replaces cmd.exe start, so a file name
  containing & is never parsed as a shell command.
- Unsupported @page margins: !important is taken as the value; auto, calc, px
  and similar forms fall back to the uniform 18 mm box with a warning; one bad
  preset no longer blanks the preview route.
- Bundle import conflicts by id or by name; duplicate names inside a bundle are
  refused.
- A failed UI DSH print reports the job failure, so the Host closes the job and
  its loopback server before the browser fallback runs.
- Tests now cover the fence and method table of every route, the name
  conflict, the margin fallback, and the preview isolation.

The final-review commit also records two limitations honestly: the browser
fallback does not run afterExport, and jobTimeoutMs/allowRemoteImages are not
wired in v2. Manual S2/S3/S4 and the Windows matrix are recorded in
V2-VERIFICATION.md; no functional gate remains.

S2 also found two print-option defects; both are fixed at 4343056:

- generateDocumentOutline alone produces no outline; generateTaggedPDF is
  required. Both follow the pdf.outline switch.
- The header and footer templates now take the page's left and right margins as
  padding, so a left-aligned header starts at the text edge rather than the
  paper edge.

## Merge and release

1. Manual gates are recorded in docs/V2-VERIFICATION.md; the Windows run
   passed on 2026-11-15.
2. Merged v2-dsh-printing into main at 02c0344 on 2026-11-15.
3. Version 0.1.1 is the npm release. No runtime dependency was added.
4. If the samples or docs images should reflect the new renderer output,
   regenerate them with a one-off MD2PDF_HOME before publishing.
5. Pushed to origin/main on 2026-11-15; this record follows the merge.

## DSH 0.3.0 compatibility fix (2026-12-17)

The installed Desktop package reports `@deepseek-ai/dsh` 0.3.0-rc.1. Opening
Settings → dsh-md2pdf returned HTTP 503 with no JSON body. DSH's
`v0.2.2-rc.2/connection-page-peer` guide records that Connection removed
`requestRejection`; WebServer routes now declare `auth` and require an
admitted Peer before the handler runs. `index.js` still called
`ctx.connection.requestRejection()` from each handler. Its catch returned
503 and ended the response without a body.

Changed `index.js` to drop the `connection` dependency and the per-handler
fence. Every `webServer.register` route now declares `auth: 'required'`.
The Host injects only `webServer` and `tools`. Tests mount a modern fake
WebServer with no Connection service and assert the required policy on all
11 routes. After rebasing onto v0.1.1, the full suite passed:
203 render / 80 document config / 131 print options / 118 presets / 25 previews /
72 dsh preview / 5 printer / 42 print server / 80 print jobs / 136 export /
94 after export / 306 broker / 135 client UI. Windows skipped three symlink
checks in export.

Live verification: `plugin_manager` `set_plugin` on `include:md2pdf` with
`enabled: true` returned `application: applied`; the row stayed
`fiberPhase: active`. Reopened Settings → dsh-md2pdf in the running Desktop
window. It showed 打印引擎：DSH 内置, three presets (Lark, 红头公文, 学术论文),
the font table, and the selected preset 学术论文. The settings window showed
neither 读取预设失败 nor no JSON body.

Environment facts for this profile: a linked Host change reloads through
plugin recomposition; a Client-only change reloads with a page refresh.
Historical `docs/V2-VERIFICATION.md` and the Windows report were not edited.

## macOS verification and 0.1.2 (2026-12-17)

macOS reports `@deepseek-ai/dsh` 0.3.0-rc.3. The desktop profile still held an
npm-installed 0.1.1 copy, so the pulled commit was not loaded. Removing that
bundle and installing this repository directory through `plugin_manager` made
the profile entry a link to the repository. Then all 13 suites passed (1430
checks). The live WebServer exposed all 11 md2pdf routes with
`auth: 'required'`; an unauthenticated `GET /md2pdf/settings` returned 401, and
the live settings handler returned 200 with three presets, `paper` selected,
and 17 fonts. A live `md2pdf_export` produced a valid 2-page A4 PDF (284,588
bytes, `engine: dsh`, `generator: builtin`, 927 ms). The user confirmed that
Settings → dsh-md2pdf shows the print engine and the three presets. Version
0.1.2 is the npm release for the DSH 0.3 compatibility change.

## Plugin page settings tab and 0.1.3 (2026-12-29)

DSH 0.4.0-rc.1 adds Settings and Overview tabs to an installed bundle's page. The bundle keeps its `settings.section` entry for system Settings and adds a second registration in `plugins.bundle.settings` (id `md2pdf`, order 160) through `ctx.slots.inject`. The wrapper renders the existing settings page only for `{ kind: 'bundle', pkg: { name: 'dsh-md2pdf' } }` and returns null otherwise. `plugins.bundle.settings` exists only from DSH 0.4.0-alpha.1, so 0.2.x/0.3.0 wait without registering and keep their old behavior; no version parsing and no `plugins.bundle.config` were needed.

The local desktop profile is linked to this repository at version 0.1.1 (the npm 0.1.2 copy was removed first). The user visually confirmed that Plugins → dsh-md2pdf → 设置 shows the settings page and that disabling and re-enabling the plugin restores it. System Settings keeps its dsh-md2pdf entry. All 13 suites passed on 2026-12-29 against this base: 203 render / 80 document config / 131 print options / 118 presets / 25 previews / 72 dsh preview / 5 printer / 42 print server / 80 print jobs / 136 export / 94 after export / 306 broker / 140 client UI; Windows skipped three symlink export checks. Version 0.1.3 is the GitHub release for this change; npm publish is deferred to another authorized device.

Docs: change recipes and tooling details moved from AGENTS.md to docs/DEVELOPMENT.md; AGENTS.md is now 9204 bytes, within its 9216-byte injection budget.
