# Suggestions

Notes from using `colorimetry-plot` as a downstream consumer, gathered while
building figures for the book *Seventeen Eyes* (`~/Projects/the-measure-of-color`,
`tools/figure-plots/`). They are a user's view, not a maintainer's plan — nothing
here is a commitment, and anything worth doing should graduate into `CHANGELOG.md`
under `## Unreleased` when it is actually done.

Each item says what happened, what it cost, and where to look. Ordered by how
much friction it caused, not by how hard it is to fix.

---

## 0. A bug: `x_axis_description` reserves its space in the top margin

`src/chart.rs`, `x_axis_description`. The text is drawn *below* the axis —

```rust
.set("y", py + Self::DESCRIPTION_OFFSET as f64)
.set("dominant-baseline", "text-before-edge")
```

— but the space for it is reserved in `margins[0]`:

```rust
self.margins[0] = self.margins[0].max(Self::DESCRIPTION_HEIGHT + Self::DESCRIPTION_OFFSET);
```

`src/chart.rs:179` documents the order as `// top, right, bottom, left`, and the
neighbouring methods agree with that: `x_labels` sets `margins[2]`, and
`y_axis_description` sets `margins[3]`. This one should be `margins[2]`.

**It is worse than one margin's worth**, because `update_view` counts the top
margin twice:

```rust
let vh = self.plot_height + 2 * self.margins[0] as u32 + self.margins[2] as u32;
```

With the current constants that is `2 × (20 + 36) = 112` user units of empty
space above every chart that carries an x-axis title, and nothing reserved below
it. It is silent: the chart renders, the title lands in the right place, and the
only symptom is a hole over the plot that looks like a layout mistake in the
consuming figure.

It cost real time on three figures in the book before the cause was found —
each looked like the caller's own spacing error. The workaround in those figures
is to stop calling `x_axis_description` and draw the title as ordinary text
beneath the plot. Worth noting for anyone doing the same: the plot area comes
out horizontally centred within the element, because `update_view` adds the left
margin twice to the width, so the element's own centre is the correct x for a
hand-drawn axis title.

## 1. There is no way to place free text in data coordinates

Charts can label axes, ticks, spectral-locus wavelengths and Planckian
temperatures, and can pin a label to a point with `label_pin`. There is no
method for "put this string at this chromaticity."

The workaround in use is to pin a label with a zero-radius marker and a
zero-length leader:

```rust
chart.label_pin((0.452, 0.856), 0.0, (0, 0), "Ellipses ten times actual size", class("scale-note"))
```

That works, but it emits a `<circle r="0">` and a zero-length `<line>` that the
caller then has to suppress in CSS — see item 2, which is the same bug seen from
the other end.

**Suggested:** a `text` method on `XYChart`, delegated to `XYChromaticity` like
the rest:

```rust
pub fn text(self, at: (f64, f64), text: impl AsRef<str>, anchor: Anchor, style_attr: Option<StyleAttr>) -> Self
```

with `Anchor` covering the eight compass positions `label_pin` already computes
internally (`src/chart.rs:412`).

---

## 2. The universal selector in `DEFAULT_CSS` defeats inheritance

`src/svgdoc.rs:24`:

```css
* {
    fill: none;
    stroke: black;
    stroke-width: 1px;
    stroke-linecap: round;
}
```

Two distinct problems come out of this, and both cost real time to diagnose
because neither is visible in the API.

**A zero-length round-capped line paints a dot.** Placing the two-line scale note
on the book's MacAdam figure printed a bullet in front of each line. The cause is
`stroke-linecap: round` applied to the zero-length leader from item 1.

**`*` beats inheritance, so a group cannot turn off its children's stroke.** The
obvious fix — `stroke: none` on the parent group's class — does nothing, because
`*` matches the `line` and `circle` children *directly*, and a direct match wins
over an inherited value regardless of how specific the parent's selector is.
Every consumer stylesheet therefore has to name the child elements:

```scss
.scale-note {
    stroke: none;
    line, circle { stroke: none; fill: none; }   // the rule that actually works
}
```

The same trap applies to text: a `text` child inside a stroked group needs an
explicit `stroke: none`, or the library's default outlines every glyph. The
book's stylesheets carry that workaround in several places.

**Suggested,** roughly in order of preference:

1. Scope the defaults to the library's own output — put a class on the document
   root and write `.cmplot *` — so consumer rules on their own groups are not
   pre-empted by a selector they cannot outrank.
2. Or drop `stroke-linecap: round` from the universal rule and set it only where
   line ends actually matter.
3. Or, at minimum, document it: a short "styling gotchas" section in the crate
   docs saying that `*` will beat inheritance and that group-level `stroke: none`
   does not do what it looks like it does.

Option 1 is the real fix. The other two just make the surprise cheaper.

---

## 3. No ellipse primitive, in a library whose main subject has ellipses on it

`colorimetry`'s own documentation (`~/Projects/colorimetry/src/lib.rs:243`)
describes the chromaticity diagram as the thing that "appears on every LED and
luminaire datasheet as the backdrop for color point tolerance MacAdam ellipses
and ANSI chromaticity bins." Neither of those can currently be drawn without the
caller generating the points.

The book's figure builds each of MacAdam's twenty-five as a 96-point polyline
and hands it to `plot_shape`
(`the-measure-of-color/tools/figure-plots/src/bin/ch18_fig1.rs`). That is not
hard, but it is the same twenty lines every consumer will write, and it is easy
to get subtly wrong: an ellipse in *data* coordinates is not an SVG `<ellipse>`
whenever the x and y scales differ, so the naive implementation — emit an
`<ellipse>` and rotate it — is wrong in general. The library knows the scales;
the caller has to rediscover them.

**Suggested:**

```rust
pub fn plot_ellipse(self, centre: (f64, f64), semi_axes: (f64, f64), angle_deg: f64,
                    style_attr: Option<StyleAttr>) -> Self
```

drawn in data coordinates and correct under a non-uniform scale. A convenience
that takes a quadratic form `(g11, g12, g22)` directly would suit the
colorimetric literature, where local metrics are usually published that way
rather than as axes and an angle — MacAdam 1943 Eq. 5 being the canonical case.

An `.plot_ansi_bins()` or similar could follow later; the primitive is the part
that matters.

---

## 4. Physical size is not part of the API, so type size drifts per figure

Documents are sized in user units. A PDF or PNG converter reads those as 96 dpi
pixels, so a figure exports at its pixel size in inches and gets rescaled on
import. Meanwhile the stylesheet sets type and stroke widths in `px`, so the same
rule lands at a different point size in every figure whose document happens to be
a different number of units wide.

The second half is the nastier one, because nothing reports it. A figure drawn at
538 units printed its stylesheet's 8 pt rules at 9.9 pt, and the only symptom was
that the labels looked slightly large.

The book carries a post-processing step for exactly this
(`the-measure-of-color/tools/figure-plots/src/lib.rs`, `finish()`): it reads the
`viewBox` back off the saved SVG, stamps `width`/`height` in inches, and rescales
every length in the compiled CSS by the ratio between the figure's actual units
per inch and a reference. Every figure calls it. It works, but it is a workaround
for a missing concept.

**Suggested:** let the document carry its intended physical width.

```rust
SvgDocument::new().set_physical_width_in(5.8)
```

Emit `width`/`height` in inches from it, and either scale the compiled CSS to
match or expose the resulting scale factor so the caller can. Authoring
stylesheets against a documented reference size — "these px values are correct at
N units per inch" — would remove the whole class of problem.

---

## 5. `XYChromaticity` hides the chart the delegate macro wraps

`XYChart` exposes `to_plot` (`src/chart.rs:64`), `plot_height`, and `margins` as
`pub`. `XYChromaticity` holds its `xy_chart` as `pub(crate)`
(`src/chart/chromaticity/xy.rs:44`), so from outside the crate none of them are
reachable on a chromaticity chart.

That is what forces item 1's workaround. It also makes it impossible to compose
custom SVG over a chromaticity plot at known coordinates: a consumer who wants a
callout box, an inset, or a second annotation layer has no way to ask where a
chromaticity lands in the rendered element.

**Suggested:** either

```rust
pub fn chart(&self) -> &XYChart
```

or re-export the two things callers actually need — the coordinate transform and
the plot area's offset and size within the rendered SVG.

---

## 6. `flow()` is `todo!()` for more than one plot

`src/svgdoc.rs`, `flow()`: one plot is centred; `_ => todo!()`.

Any multi-panel figure therefore has to bypass `SvgDocument` and hand-compose an
`svg::Document`: render each chart, read `width` and `height` back off the
returned element by parsing its attributes, compute positions, and re-add the
stylesheet by hand. The book does this for a four-panel figure
(`the-measure-of-color/tools/figure-plots/src/bin/ch16_fig2.rs`, lines 118–160),
including re-running `grass` on the SCSS itself, because that path skips
`SvgDocument` entirely.

**Suggested:** a simple row/column/grid flow with a gap, enough to place *n*
equally-sized plots. Panel titles above each plot are the other thing every
multi-panel consumer then writes by hand, so a hook for them would earn its
place.

---

## 7. Smaller notes

- **`label_pin` mixes coordinate systems.** `cxy` is in data coordinates while
  `r` and the angle-and-length pair are in pixels. Reasonable, but worth a line
  in the doc comment, since the two are adjacent in the signature.
- **`label_pin`'s angle convention** is documented only by its implementation
  (`src/chart.rs:391`, `360 - ((angle + 360) % 360)`, then a match on octants).
  The compass constants at `src/svgdoc.rs:39` are the intended vocabulary but are
  not mentioned in `label_pin`'s own docs.
- **Rendering a gamut as a wash.** `plot_rgb_gamut` takes a `StyleAttr`, and
  `opacity` on the group works. Worth an example: a full-strength gamut fill
  overwhelms anything plotted over it, and a consumer's first instinct is that
  the fill is not stylable.
- **`process::exit(1)` inside `flow()`** (`src/svgdoc.rs`) when a sub-element is
  larger than the document. A library killing the process is awkward for anything
  batching figures; returning an error would be kinder.

---

## What is not a problem

Recorded so it does not get "fixed":

- **SCSS via `include_str!` and `append_scss` is a good design.** Keeping style
  in a real `.scss` file, editable with syntax highlighting, and compiling it at
  render time, works well and scales to a book's worth of figures.
- **The builder API reads cleanly**, and the delegate macro keeps
  `XYChromaticity` and `XYChart` in step without `Deref`.
- **`class()` as the common style hook** is the right level: it keeps the
  colour decisions in the stylesheet where a designer can reach them, rather
  than in the plotting code.
