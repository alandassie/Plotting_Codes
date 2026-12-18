# Addendum to the EnergyLevels input guide (updated 12 November 2026)

New input options, available in the readable `[figure]` / `[levels N]` format.
Legacy `OUTPUT FILE` inputs keep the previous behavior (all new settings take
their defaults there). Note: the earlier experimental `column_spacing` setting
has been **removed** — `column_width` below is the effective control.

## 1 / Column width — `[figure]` setting `column_width`

| Setting | Default | Meaning / allowed values |
| --- | --- | --- |
|  column_width | 0.7 | Length of each level line as a fraction of the column pitch (the center-to-center distance between columns, auto-sized from the energy range). Must satisfy 0 < value < 1; the rest of the pitch is the gap between columns. This is the setting that visibly changes how long the state lines look: 0.9 gives long lines with narrow gaps, 0.3 gives short lines with wide gaps. |

```ini
[figure]
column_width = 0.7    # default: 70% line, 30% gap
# column_width = 0.45 # shorter lines, wider gaps between columns
```

Invalid values (0, 1, negatives, >= 1, non-numbers) are rejected with a
diagnostic.

## 2 / Column names — `[dataset N]` setting `name`

The column title under each column is simply the dataset name:

```ini
[dataset 1]
name = Exp-$^{39}$Ca-
[dataset 2]
name = GSM
```

The names are drawn as x-axis tick labels centered under each column, below
the bottom panel (also with axis breaks), at `title_size` points. Because
they are real tick labels, `tight_layout` reserves room for them, so they are
always fully visible — they can no longer be clipped at the figure edge. The
x tick marks themselves are hidden; only the labels are shown.

## 3 / Label connector line — `label_line` yes/no

Draws a thin black line from the end of a level line to its side spin-parity
label. Useful together with `label_dy` for close doublets, where the shifted
label could otherwise be ambiguous.

| Where | Default | Meaning |
| --- | --- | --- |
|  `[figure]` `label_line` | no | Default for every state in the file. |
|  per state row, `label_line=yes/no` | figure value | Overrides the figure default for that state only. |

```ini
[levels 3]
# id energy width uncertainty j parity label_index jpi bottom top [options]
8  0.0    -1.0  -1.0  1  1  1  right  None  None  link=4  label_dy=-0.045  label_line=yes
9  0.029  -1.0  -1.0  2  1  1  right  None  None  link=4  label_dy=0.035   label_line=yes
```

The connector runs from the end of the level line nearest the label to the
label anchor, so it follows `label_dy`. It is drawn only when the state has a
side label (`jpi` left or right). Values `yes/no/true/false/1/0` are accepted,
case-insensitive. `--convert` writes the option back as `label_line=yes/no`.

The connector touches neither the level line nor the label: it is inset at
both ends, leaving a white gap on each side (3% of the level-line length per
end, the `ED.label_line_gap` code constant, clamped so a visible line always
remains), so the black line is clearly separate from both.

## 3b / Horizontal label shift — per-state option `label_dx`

`label_dx=<number>` shifts only the side spin-parity label horizontally, in x
data units, on top of its default position just past the end of the level
line. Positive values move the label to the right (away from a right-side
label, toward a left-side one); negative values move it left. Like
`label_dy`, it is a per-state option only (default 0), and the `label_line`
connector follows it: the connector still runs from just past the end of the
level line to the shifted label anchor.

```ini
[levels 3]
# id energy width uncertainty j parity label_index jpi bottom top [options]
8  0.0    -1.0  -1.0  1  1  1  right  None  None  link=4  label_dy=-0.045  label_dx=0.02  label_line=yes
```

`--convert` writes it back as `label_dx=<number>`.

## 4 / Broken energy axis — `[figure]` setting `axis_break`

| Setting | Default | Meaning / allowed values |
| --- | --- | --- |
|  axis_break | none | `none`, or pairs of comma-separated displayed-energy values `low1, high1, low2, high2, ...`. The y axis jumps inside every `(low, high)` gap, drawn as one stacked panel per energy range, all sharing the x axis, with the spines facing each gap hidden and `//` break marks drawn, as in a classic broken-axis plot. A single pair `low, high` gives the usual two-panel break; more pairs give more breaks. |

```ini
[figure]
axis_break = none                  # default
# axis_break = 0.2, 2.4            # one break between 0.2 and 2.4 MeV
# axis_break = 0.2, 0.5, 2.4, 3.0  # two breaks: (0.2, 0.5) and (2.4, 3.0)
```

Values are in displayed units, i.e. after `reference_energy` is subtracted,
and must strictly increase (each `low` smaller than its `high`, gaps must not
overlap). Panel heights are proportional to each range's energy span. Levels,
width boxes, error bars and labels are clipped at each gap; links are the
exception — each link is drawn as one continuous straight line across the
gap(s) (a `ConnectionPatch` between the two endpoint panels), so a link
crossing a break never shows a discontinuity. No state may lie strictly
inside any gap — such inputs are rejected with an error naming the offending
line. Ticks use the usual `ticks` spacing on each panel; the gaps themselves
get no ticks. Not available in the legacy `OUTPUT FILE` format (it stays
`none`). The panels are created through a plain gridspec with height ratios
only, so `fig.tight_layout()` in `EnergyLevels.py` stays fully compatible and
does not emit the "Axes that are not compatible with tight_layout" warning.

With many breaks the individual panels can become shorter than their own
decorations (tick labels, `//` marks); real matplotlib then prints
`UserWarning: Tight layout not applied. tight_layout cannot make Axes height
small enough to accommodate all Axes decorations.` and skips the layout.
`EnergyLevels.py` handles this automatically: it retries `tight_layout` with
progressively smaller padding (1.08, 0.5, 0.2, 0.05) and, if every attempt is
refused, falls back to fixed figure margins — so the figure is always laid
out, and `break_gap` is applied afterwards either way. No input change is
needed; if you ever see that warning, the fallback has already kicked in.

## 5 / Break gap size — `[figure]` setting `break_gap`

| Setting | Default | Meaning / allowed values |
| --- | --- | --- |
|  break_gap | 0.04 | White gap between the two panels of an axis break, as a fraction of the average panel height. Must satisfy 0 <= value <= 1. Only used when `axis_break` is set. The gap is applied with `fig.subplots_adjust(hspace=...)` after `tight_layout()`, so it can be pinned small (e.g. 0.02) without triggering the tight_layout incompatibility warning. |

```ini
[figure]
axis_break = 0.2, 2.4
break_gap = 0.04    # default
# break_gap = 0.015 # tighter break, less white space between the panels
```

## 6 / Y-axis label distance — `[figure]` setting `ylabel_pad`

| Setting | Default | Meaning / allowed values |
| --- | --- | --- |
|  ylabel_pad | 4.0 | Padding between the energy-axis label and the axis (tick labels), in points. Must be >= 0. Smaller values pull `Energy (MeV)` closer to the axis; larger values push it outward. In single-panel figures it is the usual `labelpad` of `set_ylabel`; with an axis break the figure-level label is repositioned after `tight_layout()` so it hugs the axis by exactly this amount. |

```ini
[figure]
ylabel_pad = 4.0    # default (matplotlib's default labelpad)
# ylabel_pad = 1.0  # label nearly touching the tick labels
```

## 7 / Error-bar cap size — `[figure]` setting `errorbar_head`

| Setting | Default | Meaning / allowed values |
| --- | --- | --- |
|  errorbar_head | 10.0 | Size of the error-bar end caps, as a multiple of the level-line length (the same scale `width_spacing` uses for width boxes). Must be >= 0; `0` draws a plain vertical line without caps. Default 10 reproduces the previous hardcoded size. |

```ini
[figure]
errorbar_head = 10.0   # default
# errorbar_head = 4.0  # smaller caps, like in the reference figures
# errorbar_head = 0    # no caps at all
```

## 8 / Dataset name position — `[dataset N]` setting `name_pos`

| Setting | Default | Meaning / allowed values |
| --- | --- | --- |
|  name_pos | auto | `auto`, or two comma-separated numbers `x, y` in **figure fractions**: x = fraction of the figure width from the left, y = fraction of the figure height from the bottom, each in [0, 1]. `auto` draws the dataset `name` as an x tick label centered under its column, below the bottom panel (the behavior of section 2). `x, y` instead draws the name as a centered text at that relative figure position, at `title_size` points, and the column then has no tick label. |

```ini
[dataset 1]
name = Exp-$^{39}$Ca-
name_pos = auto         # default: tick label under the column center
# name_pos = 0.25, 0.8  # name drawn at 25% of the figure width, 80% of its height
```

Use this to move a column title out from under the axis, e.g. above the
columns or into empty space. Because the position is relative to the figure
(not the data scale), it lands identically with or without an axis break and
is never clipped by a panel. Values outside [0, 1], a single number, or
non-numbers are rejected with a diagnostic. `--convert` writes the setting
back as `name_pos = x, y` (omitted when `auto`). Not available in the legacy
`OUTPUT FILE` format (it stays `auto`).

## 9 / Free-floating text — `[text N]` sections

Add any text anywhere on the figure. Positions are **figure fractions**, not
data coordinates: x = fraction of the figure width from the left, y = fraction
of the figure height from the bottom, each in [0, 1] — so the text stays put
regardless of the energy range or axis breaks. Each section needs `x`, `y`,
and `label`; `size` is optional:

| Setting | Default | Meaning / allowed values |
| --- | --- | --- |
|  x, y | required | Position as fractions of the figure size, each in [0, 1] (e.g. `0.5, 0.5` = figure center). Values outside [0, 1] are rejected. |
|  label | required | The text itself. Quote it if it contains spaces (`label = "some note"`); math is fine (`label = "$\Lambda$"`). |
|  size | font_size | Font size in points; must be > 0. |

```ini
[text 1]
x = 0.5
y = 0.9
label = "some note"
size = 9.0

[text 2]
x = 0.1
y = 0.05
label = g.s.
```

Sections may appear in any order and need not be numbered contiguously, but
each `[text N]` must be unique. Missing `x`, `y`, or `label`, unknown keys,
and duplicate keys are rejected with a diagnostic naming the line.
`--convert` writes the sections back (quoting the label when needed).

## 10 / Horizontal threshold lines — `[threshold N]` sections

Draw a horizontal line across the whole plot at a given energy, e.g. to mark
a reaction threshold or the zero of the displayed energy. Each section needs
only `y`; everything else is optional:

| Setting | Default | Meaning / allowed values |
| --- | --- | --- |
|  y | required | Energy of the line in **displayed units** (after `reference_energy` is subtracted), same units as `axis_break`. With an axis break the line is drawn on the panel that contains y, and y must not lie inside a break gap (rejected with a diagnostic). |
|  color | -1 | `-1` = black, otherwise a tab10 color index 0..9 (same convention as dataset `color`). |
|  linestyle | -- | One of `-`, `--`, `:`, `-.`. |
|  width | 1.0 | Line width in points; must be > 0. |
|  label | none | Optional text drawn **on top of the line** (right-aligned, baseline on the line). Quote it if it contains spaces; math is fine. |
|  label_x | 0.98 | Horizontal position of the label as a fraction of the **figure width**, 0..1 (default: right edge of the figure). |
|  size | font_size | Label font size in points; must be > 0. |

```ini
[threshold 1]
y = 0.0
linestyle = --
label = "threshold"

[threshold 2]
y = 2.36
color = 1
linestyle = :
width = 2.0
label = "Q = 2.36 MeV"
label_x = 0.5
size = 9.0
```

The line spans the full width of its panel and is drawn below the level
lines. Sections may appear in any order; each `[threshold N]` must be unique.
Missing `y`, unknown keys, and duplicate keys are rejected with a diagnostic
naming the line. `--convert` writes the sections back (quoting the label when
needed, omitting default `label_x`). Not available in the legacy
`OUTPUT FILE` format.

## 11 / Color of the bottom/top texts — `[figure]` setting `text_color`

| Setting | Default | Meaning / allowed values |
| --- | --- | --- |
|  text_color | black | `black` (default): the text under and over each level line (the `bottom`/`top` fields of a state row) is black. `level`: each of those texts takes the color of its own level line (black for `color = -1` levels, otherwise the level's tab10 color). The side spin-parity labels are unaffected and stay black. |

```ini
[figure]
text_color = black   # default
# text_color = level # bottom/top texts colored like their level line
```

Any other value is rejected with a diagnostic. `--convert` writes the setting
back. Not available in the legacy `OUTPUT FILE` format (it stays `black`).

## 12 / Extra space between columns — `[figure]` setting `column_gap`

Columns normally sit on a uniform pitch (see `column_width` in section 1).
Use `column_gap` to insert extra horizontal space after a chosen column, e.g.
to separate two groups of columns (Exp. | Cal. || CS | +CSB):

| Setting | Default | Meaning / allowed values |
| --- | --- | --- |
|  column_gap | none | `none`, or pairs `col1, gap1, col2, gap2, ...`. `col` is the 1-based column (dataset) after which extra space is inserted; `gap` is the extra width as a **multiple of the standard inter-column gap** (the gap part of the pitch, i.e. 30% of it with the default `column_width = 0.7`). Columns must strictly increase and be < the number of columns; each gap must be > 0. |

```ini
[figure]
column_gap = none      # default: uniform pitch
# column_gap = 2, 3.0  # after column 2, add 3 standard gaps of extra space
# column_gap = 1, 1.0, 3, 2.0  # two extra spaces: after columns 1 and 3
```

Level lines, side labels, links, column-name tick labels and threshold lines
all follow the shifted column positions, so links between columns on either
side of an extra gap simply stretch across it. Values are rejected with a
diagnostic (odd number of values, column out of range, non-increasing or
repeated columns, non-positive gap). `--convert` writes the setting back.
Not available in the legacy `OUTPUT FILE` format (it stays `none`).
