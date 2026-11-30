# Choose the visual that explains the idea

**Choose the visual for the scenario and the audience's question.**

![Production workflow artwork](assets/readme/workflow-dark.svg)

| Scenario | Start with |
|---|---|
| Business / company training | Decisions, processes, product demonstrations and practice cases, using a supplied brand or company template. |
| Humanities / arts / literature | Authentic works, archival images, maps, visual comparisons and short sourced excerpts. Keep it image-led; use tables only when they earn their place. |
| Academic research | A visible task, stepwise mechanism and controlled comparison. The RPT/GFT reconstruction specification applies to this branch only. |

| Visual role | Use | Keep clear |
|---|---|---|
| Authentic source image | Artworks, archival material, source figures or faithful detail crops. | Identity, provenance and relevant context; never present generated imagery as the source. |
| Application scene | A generated illustration when it explains the setting or motivation. | Hypothetical identity; no invented empirical event or photograph claim. |
| Analytical teaching example | Editable matrices, counterexamples, equations or state changes. | Assumptions and illustrative values, separate from measurements. |
| Mechanism | A readable source figure or a faithful native explanation. | Actual operations, dependencies, dimensions and source. |
| Experimental comparison | A fixed-versus-changed diagram and verified-data chart or table. | Comparator, units, sample, uncertainty and claim scope. |

Use source figures and faithful crops when they already explain the point. Recompose verified data when it improves reading. Do not guess missing values or use an image model to manufacture numbers, axes or evidence.

Keep object identities and colors stable across steps. Precise labels and analytical objects belong in editable layers. Use one main headline and a large visual, without subtitles, kickers, eyebrows or decorative small headings. Required figure labels must be large enough to read at presentation size. If a source figure is too dense, crop, zoom or split it faithfully; put the complete dense source in notes or attachments instead of shrinking it. Q&A slides use the same large type.

Notes record sources, reading order, illustrative status and limitations; after edits, synchronize them with the final frame. Inspect every rendered slide at presentation size and rerender corrected pages.

Image generation uses the available tool when appropriate; no model weights or API adapter are bundled. It is one visual option, not a required step for every figure.

## Historical reference

![Dark adaptation of an archived retrieval teaching example; candidate order is illustrative.](assets/readme/retrieval-dark.svg)

[Actual archived figure and slide](EXAMPLES.md). This ReasoningBank example combines an original overview, native explanation and a generated teaching illustration. Its candidate order was not measured. The record below preserves how that historical asset was made.

<details>
<summary>Historical ImageGen prompt · exact production text</summary>

Actual ImageGen call: **2026-11-13, 04:52:46.658 UTC**, opaque background. The prefix and composition were joined with one space.

### Shared style prefix

```text
Generate one very wide academic flow diagram for an ICLR computer science paper. Aspect ratio 3:1, tightly composed on pure white. Paper typography: crisp Arial, bold navy labels, pale UNC-blue fills, very thin muted blue-gray outlines and clean simple arrowheads. Small monochrome line icons are fine. No extraneous text or caption, no overall title, no figure number, no shadows, no gradients, no decoration. Large legible type at projected size, preserve exactly the supplied words and do not add or repeat words.
```

### Retrieval composition

```text
Composition: a left-to-right flow of three academic blocks linked by thin right arrows. First block headed “Embed new query” and one example below “What did I buy first?” Second, slightly wider block headed “Rank by cosine similarity” with exactly two rows: “1   When was my first purchase?” and “2   What is the return policy?” Highlight just row 1 in pale blue. Third block headed “Add linked atom to prompt” and one example below “Check the full order history”. The arrow to block 3 starts from the highlighted first-ranked row in block 2. Show no similarity scores, only the two rank numbers. Exactly 3 columns, no additional headings, icons optional only if they don't crowd out text. Fit complete exact wording in large clear type.
```

</details>

<details>
<summary>Source and embedding</summary>

Actual assets from the final 43-page ReasoningBank presentation. The first-purchase task derives from paper Figure 15. The new query, return-policy candidate, ordering and exact atom wording are authored teaching examples, not recorded retrieval output. The mechanism follows Appendix A.2 and the public WebArena implementation.

The generated image was cropped to **2172 × 370 px** at `(0,180)` to remove unused margins. Slide 15 contains it within `x=.65, y=4.82, w=12, h=2.28 in`, preserving its aspect ratio rather than stretching it. The skill retains this exact final crop as `assets/image-references/teaching-retrieval.png`.

This is an archival production record. The scenario and readability rules above govern new work; this academic prompt is not a universal diagram recipe or a business/arts template.

</details>
