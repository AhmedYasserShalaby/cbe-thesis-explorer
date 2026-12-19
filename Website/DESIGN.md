# CBE Thesis Explorer design

The Explorer uses a "working paper" art direction (13 Dec 2026, issue #13; plan
in `00_admin/explorer_design_research_2026-12-13/PLAN.md`). The default
appearance is paper (#F7F5F0) with ink type (#16181D); dark graphite (#111317)
is an option stored per browser. The interface is ink and paper. Color only
marks data: Banks #3B5FC4, Real Estate #C27A12, EGX30 and benchmarks gray,
hikes #C2304F with an up triangle and cuts #0E9A82 with a down triangle. The
four data colors pass the dataviz palette validator on all pairs in both modes.
Text never takes a series color.

Type: Source Serif 4 for page titles and the question, IBM Plex Sans for reading
text, controls, tables and charts, IBM Plex Mono only for codes. All are bundled
for offline use. No grain, gradients, glow, glass blur or colored shadows. One
8px radius (6px for controls), hairline rules, no nested cards.

The navigation is a solid bar with a hairline under it. Inner pages open with a
serif title and a one-sentence description.

The Story page (18 Dec 2026 redesign) opens on a cover: the serif question,
answer and two actions are centred over a full-width 2D line of the deposit
rate after each decision, which draws itself behind them while hikes and cuts
appear (it replaced the Three.js stage). A soft paper-coloured glow behind the
text keeps it readable where the line passes; the line is drawn to its measured
box, so markers keep their shape at any size. Four headline
numbers count up below it. Six chapters follow, one scene per deck slide: on
desktop the text sits beside its visual and the shorter column stays in view;
chapter 2 is a scrollytelling block in which the 155 meeting dots regroup by
decision and then become the rate chart. A sticky chapter bar shows progress.
Motion only shows a change in the data, runs once, uses transform and opacity,
and is off under reduced motion. Pill tabs, 14px panels and a theme switch that
grows from the toggle (View Transitions) come from `src/refresh.css`.

The Explore pages (Results, Statements, Markets, Methods) follow the same rules.
Each opens with an "Explore · n of 4" header and a link to its Story chapter.
Results leads with the answer (No, with four facts that count up). The other
three pages turn their main tabs into cards that carry a live number from the
current filters; on phones they fall back to the pill row. Each view opens with a
question and a one-sentence answer, and the view cross-fades when the tab
changes. New 2D visuals: index cards with sparklines (Prices), a dot plot of
first-session returns coloured by decision (After meetings; click a dot to open
the meeting), a strip of every scored meeting (By meeting; click to select) with
miss bars for the four forecasts, diverging return bars in the event tables,
year groups and decision rails in the statement list, funnel bars in the sample
table and a four-step method timeline. Every page ends with "Continue
exploring".

A second pass adds dashboard charts after BoardUI and motion after Animate UI,
React Bits, Bencho, Skiper UI and affectUI, all written by hand
(`src/components/explore/Boards.tsx`, `Motion.tsx`, `src/lib/sound.ts`):
a decision calendar on Announcement records (one cell per meeting, glyph plus
colour, counts follow the hovered year, arrow keys and Enter open a statement);
a monthly volatility heatmap on Daily returns (one neutral ramp, five
equal-count classes, a table view); a ranked list of the largest first-session
moves with a sliding sector switch; meters under the Results facts; index
cards you can scrub; odometer digits on tab-card numbers; a gliding row
highlight and arrow keys in the statement list; edge fades on wide tables; a
meeting strip you can drag or step with arrow keys; a replayable walk-forward
run on Methods; a short rise-in for opened disclosure panels; and opt-in
interface sounds (Web Audio notes, no files, off by default) in the menu.

Wording comparison has Full text, Changes only and Side by side modes.
Changed paragraphs retain their surrounding wording. Both document dates link
to their original PDFs.

## References for this preview

| Repository | Cloned revision | License | Pattern adapted |
| --- | --- | --- | --- |
| [web-design](https://github.com/xiaopu-ai/web-design) | `22a4f482cc4c` | MIT | Design spec and Linear's restrained use of contrast and dividers |
| [Spectrum UI](https://github.com/arihantcodes/spectrum-ui) | `acdc998c6482` | Apache-2.0 | Diff presentation and source links beside the material they identify |
| [Svelte Animations](https://github.com/SikandarJODD/svelte-animations) | `74a6e2c0973c` | MIT | Timeline and step navigation references |
| [Magic UI](https://github.com/magicuidesign/magicui) | `b0b2e4974b1b` | MIT | Bento Grid hierarchy and static Noise Texture |

The preview implements these patterns in the Explorer's React, CSS, and
statement-reader JavaScript. The four reference clones are separate from the
portable site.

Forecast results offers the saved evaluation and filtered meetings as
separate scopes. Both preserve the selected date range and meeting filters for
exploration. Charts appear when their views open. The plots identify series
using labels, patterns and accessible source tables. Data & methods explains
the overlapping evaluations through a compact sample table.

The interface uses one dark palette with layered gradients on the canvas and
Overview. Cards and buttons use graphite layers,
fine borders, and inset highlights. Color identifies chart series and data
marks. Print uses a light page and a print-specific chart palette.

Chart panels group chart/data, expand, export, and source actions. Table
headers highlight the active sort column. Data & methods lays out the
report, notebook, data files, and other deliverables as linked cards.

## Component references for the site-wide overhaul

The selected patterns use the existing React and CSS interface. Buttons
and dialogs use native controls. The charts use the retained ECharts bundle.

| Component | Where it appears | 21st.dev reference |
| --- | --- | --- |
| Interactive Hover Button | Main actions gain an arrow movement on hover and keyboard focus. | [Magic UI Interactive Hover Button](https://21st.dev/@dillionverma/components/interactive-hover-button) |
| Texture Button | Buttons use inset highlights and a short pressed movement. | [Cult UI Texture Button](https://21st.dev/@cult-ui/components/texture-button) |
| Copy Button | Copying a view link displays a check and a text status. | [Cubby UI Copy Button](https://21st.dev/@cubby-ui/components/copy-button) |
| Hover Border Gradient | Evidence and file cards highlight the destination on pointer hover and keyboard focus. | [Aceternity Hover Border Gradient](https://21st.dev/@manuarora700/components/hover-border-gradient) |
| Transition Panel | Research views, cohort switches, and chart data panels use short fades and slides. | [Motion Primitives Transition Panel](https://21st.dev/@ibelick/components/transition-panel) |
| Scroll Progress | The sticky toolbar shows how far down the current workspace the reader has scrolled. | [Motion Primitives Scroll Progress](https://21st.dev/@ibelick/components/scroll-progress) |
| Dynamic Toolbar | Chart actions are grouped by task. The toolbar adapts when the reader switches to source data or has a smaller screen. | [Motion Primitives Toolbar Dynamic](https://21st.dev/@ibelick/components/toolbar-dynamic) |
| Responsive Bottom Sheet | Filters, view links, and other utility dialogs open from the bottom on phones. | [Vercel Notification Popover](https://21st.dev/@patrick-xin/components/vercel-notification-popover) |
| Table Card | Data tables sit inside cards with striped rows and a highlighted active sort column. | [Reshaped Table Card](https://21st.dev/@reshaped/components/reshaped-table/card) |
| Command Menu | The existing Explorer search shows a clearer selected result and badges for result types. | [Proper UI Command Menu](https://21st.dev/@properui/components/command-menu) |

The review also considered [Magic UI Shimmer Button](https://21st.dev/@dillionverma)
and [Animated Table](https://dev.21st.dev/@arunachalam/components/animated-table).
The shipped motion runs when readers interact with a control or enter a view.

## Component references for the 17 November refresh

| Reference | Adaptation |
| --- | --- |
| [UIAble Financial Bento Grid on 21st.dev](https://21st.dev/@uiable/components/block-bento-5) | An asymmetric overview that gives the study question, matched text result, benchmarks and worked example different visual weight. |
| [Cubby UI Timeline on 21st.dev](https://21st.dev/@cubby-ui/components/timeline) | A short event timeline with a source link for the policy decision and labeled returns at the next session close. |
| [Origin UI Vertical Stepper on 21st.dev](https://21st.dev/@originui/components/stepper/vertical-with-inline-titles-and-descriptions) | A numbered walkthrough rail with a visible current step and direct access to every step. |
| [Animated Tabs on 21st.dev](https://21st.dev/@kuratlielia/components/tabs) and [shadcn/ui Tabs](https://ui.shadcn.com/docs/components/base/tabs) | Segmented research views and a compact evaluation switch with a pressed state and native keyboard controls. |
| [Datawrapper grouped bar charts](https://www.datawrapper.de/docs/category/bar-charts) | Directly labeled MAE bars with a shared scale and exact values. |

Builder OS Bento was considered for the overview. Its activity panels and
animated counters suit live operational data. The 21st.dev command-palette
collection was also reviewed. The existing palette already searches the
local archive and study files. All selected patterns were implemented in the
existing React and CSS build using bundled data.

## Patterns from current research and data websites

- The header search uses GitHub’s keyboard palette pattern. Results open
  research views, archived statements and bundled study files.
  [GitHub Command Palette](https://docs.github.com/en/get-started/accessibility/github-command-palette)
- Charts and sortable data views share a panel. The data view carries the
  current source scope, units, notes and CSV export.
  [Our World in Data chart design](https://ourworldindata.org/redesigning-our-interactive-data-visualizations)
- Active date, action and cohort filters are removable and use the same
  selection state as the filter dialog.
  [Carbon Design System](https://www.carbondesignsystem.com/building-blocks/core/components/tag/guidelines)
- View links reopen the active section and filters. The offline edition
  offers a portable fragment for the same build.
  [Our World in Data sharing](https://ourworldindata.org/you-can-now-copy-charts-to-the-clipboard-for-easy-sharing)

## Animation & micro-interaction primitives (19 November refresh)

Motion tokens in `src/theme.css` adopt Spectrum UI's exponential ease-out (`--ease-out`), spring (`--ease-spring`), and sheet-drawer (`--ease-drawer`) curves. All motion components in `src/components/ui/` compile offline into the bundle with zero external dependencies and honor `prefers-reduced-motion: reduce` and `@media print`:

- **MagicCard Spotlight & Glare Hover (`src/components/ui/magic-card.tsx`)**: Pointer-tracking CSS variable spotlight (`--mouse-x`, `--mouse-y`) on the Overview hero, benchmark/example cards, evidence destination links (with diagonal glare sweep), and the Walkthrough slide surface.
- **BorderBeam (`src/components/ui/border-beam.tsx`)**: Specular perimeter light runner via `offset-path` and `mask-composite: exclude` framing the Overview hero card (`#overview-finding`).
- **SlidingTabs (`src/components/ui/sliding-tabs.tsx`)**: `ResizeObserver`-measured `::before` sliding pill indicator on Overview evaluation switching (`.cohortSwitch`), desktop Walkthrough steps (`.walkthrough-steps ol`), workspace tabs (`.workspace-tabs`), and chart/data switches (`.chart-mode`), preserving zero extra DOM children or tab stops.
- **AnimatedMetric BlurFade (`src/components/ui/blur-fade.tsx`)**: Keyed blur-fade metric transitions in `ForecastBenchmarks` alongside spring-interpolated `.barFill` widths and `.zeroThreshold` markers.
- **Directional Walkthrough & UI Choreography (`src/Walkthrough.tsx`, `src/refinements.css`, `src/SearchPalette.module.css`, `src/controller.js`)**: Forward/backward horizontal slide entrances on Walkthrough steps with staggered fact/timeline nodes, `200ms` view entrances, `translateY`+opacity filter chip and reader panel transitions, Sonner-style toast spring entrance, staggered search results, diff-focus pulse, and GPU-composited `.chart-surface` reveal (`charts.js` keeps `animation: false` so ECharts SVG renders and exports complete synchronously).

## Minimalist chart overhaul & layout cleanup (19 November refresh)

- **Shell cleanup (`src/Shell.tsx`, `src/Shell.module.css`, `src/components/ui/primitives.css`)**: Removed the global `Sources & interpretation` footer bar across all pages (study provenance remains accessible in **Data & methods → Methods & downloads → Study limits**) and removed the fixed top `ScrollProgress` bar.
- **Modern carbon + cool mineral chart palette (`src/theme.css`, `site/Website/charts.js`)**: Replaced pastel pink/yellow/lilac and hatched decals with a restrained monochrome-and-mineral palette (Mineral Emerald `#34D399` for the winning zero-return benchmark, Glacier Sky `#38BDF8` for text-added / Banks / cuts, Mineral Teal `#2DD4BF` for Real Estate, Cool Slate `#94A3B8`/`#64748B` for EGX30 / holds / past average, Editorial Coral `#F87171` for rate increases / negative moves, and Crisp Alabaster `#E4E4E7` for deposit levels and document totals).
- **Registry-derived chart primitives (`src/components/charts/charts.css`, `src/components/charts/CoverageSummary.tsx`, `site/Website/charts.js`, `src/Overview.tsx`, `src/controller.js`)**: Adapted `@bklit` (`@bklit/bar-chart`, `@bklit/legend`, `@bklit/stat-card`) and `@evilcharts` (`@evilcharts/echarts-bar-chart`, `@evilcharts/echarts-composed-chart`, `@evilcharts/echarts-area-chart`, `@evilcharts/echarts-tooltip`, `@evilcharts/echarts-legend`, `@evilcharts/peak-echarts-bar-chart`) patterns across all ten chart views—adding rounded gradient bars, subtle track backgrounds, frosted-glass tabular tooltips, slim minimal brush sliders, hover-to-highlight series legends, a framed `.forecast-key` legend bar separated from chart containers, balanced legend padding, recessed Overview benchmark cards with delta tags, and a 5-metric KPI header + segmented stacked columns for **Coverage by year**.
