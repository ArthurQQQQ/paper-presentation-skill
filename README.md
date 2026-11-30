<img src="assets/readme/hero-dark.svg" width="100%" alt="Presentation Ready Slide Maker: match the scenario, build the story, and make every slide readable. Workflow artwork.">

<p align="center">
  <a href="https://github.com/ArthurQQQQ/paper-presentation-skill/releases/download/v2.1.0/reasoningbank-research-slides-v2.1.0.zip">Download skill</a>
  &nbsp; · &nbsp;
  <a href="EXAMPLES.md">Historical examples</a>
  &nbsp; · &nbsp;
  <a href="DIAGRAM-GUIDE.md">Visual workflow</a>
</p>

## Presentation Ready Slide Maker

**Match the scenario → choose the content → explain visually → review the rendered slides.**

- **Start with the audience and time.** Ask only for missing use case, audience and speaking duration.
- **Use the right story.** Business decisions, training practice, close reading and research evidence need different structures.
- **Keep it readable.** One main headline and a large visual. No small text, subtitles, kickers or decorative small headings. Split content instead of shrinking it.

## How it works

<img src="assets/readme/workflow-dark.svg" width="100%" alt="Identify the use case and time, choose the matching story and visuals, then synchronize notes and review.">

| Scenario | Story and visuals |
|---|---|
| Business / company training | Decisions, processes, demonstrations and practice. Use a supplied brand or company template. |
| Humanities / arts / literature | Image-led encounters, close reading and comparison. Prefer authentic works and short sourced excerpts; use fewer tables. |
| Academic research | Concrete task, stepwise mechanism, evidence and limitations. Distinguish completed findings from proposed tests. |

This is a lightweight instruction-based router, not a trained routing model. A selected reference guides the style within the readability rules. The light RPT/GFT teaching specification is the academic default only; it is not a universal business or arts template.

Source images, native diagrams, generated illustrations and charts from verified data each have a role. Required figure labels stay large. Full citations, dense source tables and detailed explanation go in notes or attachments; Q&A slides follow the same readable type rules. Every new deck gets a content review and a separate inspection of its rendered typography.

The dark palette belongs to this GitHub showcase. [Content decisions](CONTENT-GUIDE.md) · [Duration examples](DURATION-GUIDE.md)

## A historical teaching example

<img src="assets/readme/retrieval-dark.svg" width="100%" alt="Dark adaptation of a historical ReasoningBank teaching example. Candidate ranking is illustrative, not measured.">

[Actual archived slides](EXAMPLES.md) · [Visual roles and historical prompt](DIAGRAM-GUIDE.md)

## Use it

1. Download and extract the complete release ZIP.
2. Move `artifact-template-reasoningbank-research-slides` into `~/.codex/skills/`.
3. Supply the material, use case, audience and time:

```text
Use $artifact-template-reasoningbank-research-slides
Make a 20-minute academic talk from this paper for an ML audience,
plus 5 minutes Q&A. Use large text and visual explanations.
```

You can also ask for company training or a humanities talk. The display name is **Presentation Ready Slide Maker**; the folder and invocation stay compatible. Name, institution, reference template and palette are optional settings after the content plan. A preferred color can seed a coordinated palette.

<details>
<summary>Package and provenance</summary>

The v2.1.0 package includes the scenario-routing instructions, the RPT/GFT academic visual reconstruction specification, and the historical 43-page ReasoningBank PPTX/PDF and page images. The business and humanities branches are instructions, not bundled reference-deck binaries. The package does not contain a private GFT paper, deck or dataset. The retained PPTX is the ReasoningBank archive, not an RPT/GFT original; without a supplied RPT source, the academic style is reconstructed from the specification.

Generated scenes and analytical teaching examples must be identified as illustrations. Empirical values, units, comparisons and uncertainty remain traceable to sources. Native teaching objects and verified-data tables can be editable; embedded source-image labels remain rasterized. No image-model weights or API adapter are bundled.

The examples above are historical assets, not newly generated GFT, business or arts deck tests. Each new presentation requires its own content and rendered visual review. Personal profiles, credentials, private research files and chat traces are excluded.

[Release and checksum](https://github.com/ArthurQQQQ/paper-presentation-skill/releases/tag/v2.1.0)

</details>
