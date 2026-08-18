# Diagram patterns

Copy-paste these SVGs into a chapter, then swap labels. Stroke color is the chapter color (`var(--c-1)` … `var(--c-6)`). Marker `fill` must match that hex (CSS variables do not work inside `<marker>` in every browser).

**Rules**

- 5–8 visual elements maximum. A second diagram is allowed only if it adds a comparison (off vs on, before vs after, two paths).
- Every box and arrow has a label.
- Caption above the SVG: `FIG. 0X — DESCRIPTION` in `<p class="fig-cap">`.
- Unique `id` on every `<marker>` in the file (`a1`, `a2`, …). Duplicate ids steal arrowheads from earlier diagrams.

## Color discipline

| Role | Value | Use |
|------|--------|-----|
| Primary box fill | `#16181b` | Default surfaces |
| Elevated box fill | `#1c1f23` | The important box, the “on” path, the hub |
| Stroke / arrows | `var(--c-N)` | Chapter color only |
| Body text | *no fill* | CSS sets `fill: var(--ink)` on `.diagram text` |
| Secondary label | `class="label-dim"` | File names, asides |
| Quiet aside | `class="label-italic"` | Caption under the figure |
| Box title | `class="title"` | Slightly larger |

**Never** set `fill="#0e0f11"` (or any dark fill) on `<text>`. It disappears on the dark canvas.

Marker template (replace the hex with the chapter color):

```html
<defs>
  <marker id="a1" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 z" fill="#6eb5c8"/></marker>
</defs>
```

Hex map: `--c-1` `#6eb5c8` · `--c-2` `#e0b56a` · `--c-3` `#d4785c` · `--c-4` `#7aaf7e` · `--c-5` `#b08cc4` · `--c-6` `#d4c07a`. Neutral arrows (overview diagrams that mix chapters) may use `#9b968b` (`--muted`).

---

## 1. Flow

A cycle or branching path. Use for loops, pipelines, “then what.”

```html
<p class="fig-cap">FIG. 0X — One pass through the loop.</p>
<svg class="diagram" viewBox="0 0 840 300" role="img" aria-label="Flow: reason, act, observe">
  <defs>
    <marker id="flow" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 z" fill="#6eb5c8"/></marker>
  </defs>
  <rect x="40" y="110" width="150" height="70" rx="8" fill="#16181b" stroke="var(--c-1)" stroke-width="1.6"/>
  <text x="115" y="140" text-anchor="middle" class="title">START</text>
  <text x="115" y="160" text-anchor="middle" class="label-dim">one call</text>

  <rect x="250" y="40" width="170" height="70" rx="8" fill="#1c1f23" stroke="var(--c-1)" stroke-width="1.6"/>
  <text x="335" y="70" text-anchor="middle" class="title">branch?</text>
  <text x="335" y="90" text-anchor="middle" class="label-dim">yes → act</text>

  <rect x="490" y="40" width="170" height="70" rx="8" fill="#16181b" stroke="var(--c-1)" stroke-width="1.6"/>
  <text x="575" y="70" text-anchor="middle" class="title">ACT</text>
  <text x="575" y="90" text-anchor="middle" class="label-dim">do the work</text>

  <rect x="490" y="180" width="170" height="70" rx="8" fill="#16181b" stroke="var(--c-1)" stroke-width="1.6"/>
  <text x="575" y="210" text-anchor="middle" class="title">OBSERVE</text>
  <text x="575" y="230" text-anchor="middle" class="label-dim">feed result back</text>

  <rect x="250" y="180" width="170" height="70" rx="8" fill="#1c1f23" stroke="var(--c-1)" stroke-width="1.6"/>
  <text x="335" y="210" text-anchor="middle" class="title">no</text>
  <text x="335" y="230" text-anchor="middle" class="label-dim">natural end</text>

  <rect x="710" y="180" width="100" height="70" rx="8" fill="#16181b" stroke="var(--c-1)" stroke-width="1.6"/>
  <text x="760" y="220" text-anchor="middle" class="title">Done</text>

  <line x1="190" y1="145" x2="248" y2="75" stroke="var(--c-1)" stroke-width="1.4" marker-end="url(#flow)"/>
  <line x1="420" y1="75" x2="488" y2="75" stroke="var(--c-1)" stroke-width="1.4" marker-end="url(#flow)"/>
  <line x1="575" y1="110" x2="575" y2="178" stroke="var(--c-1)" stroke-width="1.4" marker-end="url(#flow)"/>
  <line x1="490" y1="215" x2="192" y2="155" stroke="var(--c-1)" stroke-width="1.4" marker-end="url(#flow)"/>
  <line x1="190" y1="145" x2="248" y2="215" stroke="var(--c-1)" stroke-width="1.4" marker-end="url(#flow)"/>
  <line x1="420" y1="215" x2="708" y2="215" stroke="var(--c-1)" stroke-width="1.4" marker-end="url(#flow)"/>
  <text x="420" y="280" text-anchor="middle" class="label-italic">Guardrail (not drawn): hit a max, then hard stop.</text>
</svg>
```

---

## 2. Sequence

Left-to-right steps. Use for “this, then this, then this.” No cycle.

```html
<p class="fig-cap">FIG. 0X — The turn in order.</p>
<svg class="diagram" viewBox="0 0 840 180" role="img" aria-label="Sequence of four steps">
  <defs>
    <marker id="seq" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 z" fill="#6eb5c8"/></marker>
  </defs>
  <rect x="24" y="50" width="150" height="70" rx="8" fill="#16181b" stroke="var(--c-1)" stroke-width="1.6"/>
  <text x="99" y="80" text-anchor="middle" class="title">1. Receive</text>
  <text x="99" y="100" text-anchor="middle" class="label-dim">the input</text>

  <rect x="230" y="50" width="150" height="70" rx="8" fill="#16181b" stroke="var(--c-1)" stroke-width="1.6"/>
  <text x="305" y="80" text-anchor="middle" class="title">2. Classify</text>
  <text x="305" y="100" text-anchor="middle" class="label-dim">cheap model</text>

  <rect x="436" y="50" width="150" height="70" rx="8" fill="#1c1f23" stroke="var(--c-1)" stroke-width="1.8"/>
  <text x="511" y="80" text-anchor="middle" class="title">3. Route</text>
  <text x="511" y="100" text-anchor="middle" class="label-dim">code, not the model</text>

  <rect x="642" y="50" width="170" height="70" rx="8" fill="#16181b" stroke="var(--c-1)" stroke-width="1.6"/>
  <text x="727" y="80" text-anchor="middle" class="title">4. Reply</text>
  <text x="727" y="100" text-anchor="middle" class="label-dim">one of two exits</text>

  <line x1="174" y1="85" x2="228" y2="85" stroke="var(--c-1)" stroke-width="1.4" marker-end="url(#seq)"/>
  <line x1="380" y1="85" x2="434" y2="85" stroke="var(--c-1)" stroke-width="1.4" marker-end="url(#seq)"/>
  <line x1="586" y1="85" x2="640" y2="85" stroke="var(--c-1)" stroke-width="1.4" marker-end="url(#seq)"/>
  <text x="420" y="160" text-anchor="middle" class="label-italic">Time moves right. Nothing here loops.</text>
</svg>
```

---

## 3. Hub-and-spoke

One center, many doors. Use for gateways, plugins, “many UIs, one brain.”

```html
<p class="fig-cap">FIG. 0X — Many doors. One brain.</p>
<svg class="diagram" viewBox="0 0 840 320" role="img" aria-label="Hub and spoke">
  <defs>
    <marker id="hub" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 z" fill="#6eb5c8"/></marker>
  </defs>
  <rect x="320" y="118" width="200" height="84" rx="10" fill="#1c1f23" stroke="var(--c-1)" stroke-width="2"/>
  <text x="420" y="152" text-anchor="middle" class="title">respond()</text>
  <text x="420" y="176" text-anchor="middle" class="label-dim">the only public method</text>

  <rect x="40" y="28" width="150" height="56" rx="8" fill="#16181b" stroke="var(--c-1)" stroke-width="1.4"/>
  <text x="115" y="52" text-anchor="middle">CLI</text>
  <text x="115" y="70" text-anchor="middle" class="label-dim">terminal</text>

  <rect x="345" y="20" width="150" height="56" rx="8" fill="#16181b" stroke="var(--c-1)" stroke-width="1.4"/>
  <text x="420" y="44" text-anchor="middle">Dashboard</text>
  <text x="420" y="62" text-anchor="middle" class="label-dim">localhost</text>

  <rect x="650" y="28" width="150" height="56" rx="8" fill="#16181b" stroke="var(--c-1)" stroke-width="1.4"/>
  <text x="725" y="52" text-anchor="middle">Chat</text>
  <text x="725" y="70" text-anchor="middle" class="label-dim">phone → laptop</text>

  <rect x="40" y="236" width="150" height="56" rx="8" fill="#16181b" stroke="var(--c-1)" stroke-width="1.4"/>
  <text x="115" y="260" text-anchor="middle">Voice</text>
  <text x="115" y="278" text-anchor="middle" class="label-dim">wake word</text>

  <rect x="650" y="236" width="150" height="56" rx="8" fill="#16181b" stroke="var(--c-1)" stroke-width="1.4"/>
  <text x="725" y="260" text-anchor="middle">Bot</text>
  <text x="725" y="278" text-anchor="middle" class="label-dim">optional extra</text>

  <line x1="190" y1="56" x2="330" y2="140" stroke="var(--c-1)" stroke-width="1.4" marker-end="url(#hub)"/>
  <line x1="420" y1="76" x2="420" y2="116" stroke="var(--c-1)" stroke-width="1.4" marker-end="url(#hub)"/>
  <line x1="650" y1="56" x2="510" y2="140" stroke="var(--c-1)" stroke-width="1.4" marker-end="url(#hub)"/>
  <line x1="190" y1="264" x2="330" y2="190" stroke="var(--c-1)" stroke-width="1.4" marker-end="url(#hub)"/>
  <line x1="650" y1="264" x2="510" y2="190" stroke="var(--c-1)" stroke-width="1.4" marker-end="url(#hub)"/>
</svg>
```

---

## 4. Stack

Layers top to bottom. Use for prompt sandwiches, protocol layers, “what is on top of what.”

```html
<p class="fig-cap">FIG. 0X — Built every turn. Thrown away after.</p>
<svg class="diagram" viewBox="0 0 840 360" role="img" aria-label="Stacked layers">
  <rect x="180" y="24" width="480" height="48" rx="6" fill="#1c1f23" stroke="var(--c-1)" stroke-width="1.5"/>
  <text x="420" y="44" text-anchor="middle" class="title">Identity</text>
  <text x="420" y="62" text-anchor="middle" class="label-dim">who this is</text>

  <rect x="180" y="80" width="480" height="44" rx="6" fill="#16181b" stroke="var(--c-1)" stroke-width="1.2"/>
  <text x="420" y="107" text-anchor="middle">clock + model name</text>

  <rect x="180" y="132" width="480" height="52" rx="6" fill="#16181b" stroke="var(--c-1)" stroke-width="1.5"/>
  <text x="420" y="154" text-anchor="middle" class="title">retrieved facts</text>
  <text x="420" y="172" text-anchor="middle" class="label-dim">only if the gate said yes</text>

  <rect x="180" y="192" width="480" height="44" rx="6" fill="#16181b" stroke="var(--c-1)" stroke-width="1.2"/>
  <text x="420" y="219" text-anchor="middle">matching skill bodies</text>

  <rect x="180" y="244" width="480" height="44" rx="6" fill="#16181b" stroke="var(--c-1)" stroke-width="1.2"/>
  <text x="420" y="271" text-anchor="middle">last N turns</text>

  <rect x="180" y="296" width="480" height="44" rx="6" fill="#1c1f23" stroke="var(--c-1)" stroke-width="1.8"/>
  <text x="420" y="323" text-anchor="middle" class="title">user message</text>
</svg>
```

---

## 5. Hierarchy

Parent with children. Use for repo maps, “this folder owns these.”

```html
<p class="fig-cap">FIG. 0X — Read top-down.</p>
<svg class="diagram" viewBox="0 0 840 280" role="img" aria-label="Directory hierarchy">
  <rect x="20" y="20" width="800" height="40" rx="6" fill="#1c1f23" stroke="#2a2e32" stroke-width="1.2"/>
  <text x="40" y="46">project/</text>

  <rect x="40" y="80" width="160" height="70" rx="6" fill="#16181b" stroke="var(--c-1)" stroke-width="1.3"/>
  <text x="120" y="110" text-anchor="middle">src/</text>
  <text x="120" y="128" text-anchor="middle" class="label-dim">runtime</text>

  <rect x="220" y="80" width="160" height="70" rx="6" fill="#16181b" stroke="var(--c-1)" stroke-width="1.3"/>
  <text x="300" y="110" text-anchor="middle">lib/</text>
  <text x="300" y="128" text-anchor="middle" class="label-dim">shared</text>

  <rect x="400" y="80" width="160" height="70" rx="6" fill="#16181b" stroke="var(--c-2)" stroke-width="1.3"/>
  <text x="480" y="110" text-anchor="middle">tests/</text>
  <text x="480" y="128" text-anchor="middle" class="label-dim">the gate</text>

  <rect x="580" y="80" width="200" height="70" rx="6" fill="#16181b" stroke="#2a2e32" stroke-width="1.3"/>
  <text x="680" y="110" text-anchor="middle">docs/</text>
  <text x="680" y="128" text-anchor="middle" class="label-dim">not runtime</text>

  <text x="420" y="200" text-anchor="middle" class="label-dim">entry file wires them. config/ is runtime, not source.</text>
  <text x="420" y="228" text-anchor="middle" class="label-italic">Add a leaf last. Do not fork the parent to add a door.</text>
</svg>
```

---

## 6. Before / after (two-column comparison)

Same input(s), two paths. Prefer this over a second unrelated example. This is the default for a worked example.

```html
<p class="fig-cap">FIG. 0X — Same two messages. Left = flag off. Right = flag on.</p>
<svg class="diagram" viewBox="0 0 840 400" role="img" aria-label="Feature off versus on">
  <defs>
    <marker id="cmp" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 z" fill="#6eb5c8"/></marker>
  </defs>

  <text x="210" y="32" text-anchor="middle" class="title">OFF</text>
  <text x="630" y="32" text-anchor="middle" class="title">ON</text>

  <rect x="40" y="52" width="340" height="44" rx="8" fill="#16181b" stroke="var(--c-1)" stroke-width="1.4"/>
  <text x="210" y="80" text-anchor="middle">cheap input  ·  expensive input</text>

  <rect x="40" y="128" width="340" height="70" rx="8" fill="#1c1f23" stroke="var(--c-1)" stroke-width="1.6"/>
  <text x="210" y="158" text-anchor="middle" class="title">full path</text>
  <text x="210" y="178" text-anchor="middle" class="label-dim">both messages pay</text>

  <rect x="40" y="230" width="340" height="50" rx="8" fill="#16181b" stroke="var(--c-1)" stroke-width="1.3"/>
  <text x="210" y="260" text-anchor="middle">reply</text>

  <line x1="210" y1="96" x2="210" y2="126" stroke="var(--c-1)" stroke-width="1.4" marker-end="url(#cmp)"/>
  <line x1="210" y1="198" x2="210" y2="228" stroke="var(--c-1)" stroke-width="1.4" marker-end="url(#cmp)"/>
  <text x="210" y="310" text-anchor="middle" class="label-italic">The cheap input still pays for the full path.</text>

  <rect x="460" y="52" width="340" height="44" rx="8" fill="#16181b" stroke="var(--c-1)" stroke-width="1.4"/>
  <text x="630" y="80" text-anchor="middle">same two messages</text>

  <rect x="460" y="120" width="340" height="50" rx="8" fill="#1c1f23" stroke="var(--c-1)" stroke-width="1.5"/>
  <text x="630" y="150" text-anchor="middle" class="title">sorter</text>

  <rect x="460" y="198" width="155" height="70" rx="8" fill="#16181b" stroke="var(--c-1)" stroke-width="1.3"/>
  <text x="537" y="226" text-anchor="middle">cheap input</text>
  <text x="537" y="246" text-anchor="middle" class="label-dim">short path</text>

  <rect x="645" y="198" width="155" height="70" rx="8" fill="#16181b" stroke="var(--c-1)" stroke-width="1.3"/>
  <text x="722" y="226" text-anchor="middle">expensive</text>
  <text x="722" y="246" text-anchor="middle" class="label-dim">full path</text>

  <rect x="460" y="300" width="155" height="44" rx="8" fill="#1c1f23" stroke="var(--c-1)" stroke-width="1.3"/>
  <text x="537" y="327" text-anchor="middle">cheap</text>

  <rect x="645" y="300" width="155" height="44" rx="8" fill="#1c1f23" stroke="var(--c-1)" stroke-width="1.3"/>
  <text x="722" y="327" text-anchor="middle">same as off</text>

  <line x1="630" y1="96" x2="630" y2="118" stroke="var(--c-1)" stroke-width="1.4" marker-end="url(#cmp)"/>
  <line x1="580" y1="170" x2="537" y2="196" stroke="var(--c-1)" stroke-width="1.4" marker-end="url(#cmp)"/>
  <line x1="680" y1="170" x2="722" y2="196" stroke="var(--c-1)" stroke-width="1.4" marker-end="url(#cmp)"/>
  <line x1="537" y1="268" x2="537" y2="298" stroke="var(--c-1)" stroke-width="1.4" marker-end="url(#cmp)"/>
  <line x1="722" y1="268" x2="722" y2="298" stroke="var(--c-1)" stroke-width="1.4" marker-end="url(#cmp)"/>
  <text x="630" y="372" text-anchor="middle" class="label-italic">Only the expensive input wakes the full path.</text>
</svg>
```

---

## 7. Quadrant

Two axes, four buckets. Use when the punchline is “these are different kinds of thing,” not a sequence.

Layout only — same tokens. Do not invent new colors or fonts.

```html
<p class="fig-cap">FIG. 0X — Two questions. Four buckets.</p>
<svg class="diagram" viewBox="0 0 840 360" role="img" aria-label="Quadrant of two axes">
  <line x1="420" y1="36" x2="420" y2="324" stroke="#2a2e32" stroke-width="1.4"/>
  <line x1="80" y1="180" x2="760" y2="180" stroke="#2a2e32" stroke-width="1.4"/>

  <text x="240" y="28" text-anchor="middle" class="label-dim">cheap to check</text>
  <text x="600" y="28" text-anchor="middle" class="label-dim">expensive to check</text>
  <text x="48" y="100" text-anchor="middle" class="label-dim" transform="rotate(-90 48 100)">must be true</text>
  <text x="48" y="268" text-anchor="middle" class="label-dim" transform="rotate(-90 48 268)">opinion</text>

  <rect x="120" y="52" width="260" height="100" rx="8" fill="#1c1f23" stroke="var(--c-1)" stroke-width="1.5"/>
  <text x="250" y="92" text-anchor="middle" class="title">Unit test</text>
  <text x="250" y="114" text-anchor="middle" class="label-dim">did it do the thing?</text>

  <rect x="460" y="52" width="260" height="100" rx="8" fill="#16181b" stroke="var(--c-1)" stroke-width="1.3"/>
  <text x="590" y="92" text-anchor="middle" class="title">Integration</text>
  <text x="590" y="114" text-anchor="middle" class="label-dim">did the system do it?</text>

  <rect x="120" y="208" width="260" height="100" rx="8" fill="#16181b" stroke="var(--c-1)" stroke-width="1.3"/>
  <text x="250" y="248" text-anchor="middle" class="title">Judge</text>
  <text x="250" y="270" text-anchor="middle" class="label-dim">was the reply any good?</text>

  <rect x="460" y="208" width="260" height="100" rx="8" fill="#16181b" stroke="var(--c-1)" stroke-width="1.3"/>
  <text x="590" y="248" text-anchor="middle" class="title">Skip</text>
  <text x="590" y="270" text-anchor="middle" class="label-dim">do not mix these axes</text>

  <text x="420" y="344" text-anchor="middle" class="label-italic">A pass on the left is not a pass on the right.</text>
</svg>
```
