<img src="assets/readme/hero-dark.svg" width="100%" alt="Paper to Presentation: choose the content, make the mechanism visible, and ground each claim in evidence. Workflow artwork.">

<p align="center">
  <a href="https://github.com/ArthurQQQQ/paper-presentation-skill/releases/download/v2.0.0/reasoningbank-research-slides-v2.0.0.zip">Download skill</a>
  &nbsp; · &nbsp;
  <a href="EXAMPLES.md">Historical examples</a>
  &nbsp; · &nbsp;
  <a href="DIAGRAM-GUIDE.md">Visual workflow</a>
</p>

## Academic Research Slides

**Scene → task → difficulty → mechanism → controlled evidence → answer or next test.**

- **Teach the paper.** Follow one concrete case; adapt depth to the speaking time.
- **Choose the visual.** Source figures, teaching diagrams, scenario illustrations and verified-data tables each have a role.
- **Revise before delivery.** Check the argument and notes, then inspect every rendered slide and fix its typography.

## How it works

<img src="assets/readme/workflow-dark.svg" width="100%" alt="Read the paper and time, choose the reference style and visual form, then synchronize notes and review.">

Your selected reference takes priority. Otherwise, use the light RPT/GFT teaching style described in the portable visual specification. A paper talk explains completed evidence; a proposal or advisor update distinguishes that evidence from the next experiment.

The dark palette belongs to this GitHub showcase. [Content decisions](CONTENT-GUIDE.md) · [Duration examples](DURATION-GUIDE.md)

## A historical teaching example

<img src="assets/readme/retrieval-dark.svg" width="100%" alt="Dark adaptation of a historical ReasoningBank teaching example. Candidate ranking is illustrative, not measured.">

[Actual archived slides](EXAMPLES.md) · [Visual roles and historical prompt](DIAGRAM-GUIDE.md)

## Use it

1. Download and extract the complete release ZIP.
2. Move `artifact-template-reasoningbank-research-slides` into `~/.codex/skills/`.
3. Supply a paper and time:

```text
Use $artifact-template-reasoningbank-research-slides
Make a 20-minute academic talk from this paper, plus 5 minutes Q&A.
```

The display name is **Academic Research Slides**; the invocation stays compatible. Name, institution, template and palette are optional settings after the content plan.

<details>
<summary>Package and provenance</summary>

The v2.0.0 package includes current instructions, the RPT/GFT visual reconstruction specification, and the historical 43-page ReasoningBank PPTX/PDF and page images. It does not contain the private GFT reference deck. The retained PPTX is the ReasoningBank archive, not an RPT/GFT original; without a supplied RPT source, the style is reconstructed from the specification.

Generated scenes and analytical teaching examples must be identified as illustrations. Empirical values, units, comparisons and uncertainty remain traceable to sources. Native teaching objects and verified-data tables can be editable; embedded source-image labels remain rasterized. No image-model weights or API adapter are bundled.

The examples above are historical assets, not a new GFT skill-run or proof of quality for every paper. Each new report requires its own content and rendered visual review. Personal profiles, credentials, private research files and chat traces are excluded.

[Release and checksum](https://github.com/ArthurQQQQ/paper-presentation-skill/releases/tag/v2.0.0)

</details>
