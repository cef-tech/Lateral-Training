# TrackX Rep Workbooks

Interactive fill-in workbooks for TrackX field training. Students answer each prompt in their own
words, compare against a model answer, and self-mark using TrackX's own indicator language: blue for
go, yellow for no go, grey for out of view.

| File | Workbook | Questions |
| --- | --- | --- |
| `index.html` | Landing page with links and progress for both workbooks | - |
| `fundamentals.html` | 0-50 certification, software version 3.0 | 61 |
| `lateral.html` | Lateral LIF procedural training | 56 |

## Publishing

The site is served by GitHub Pages from the default branch, root folder. Settings, Pages, Build and
deployment, Deploy from a branch.

Note that GitHub Pages sites are reachable on the public internet even when the repository is
private. On GitHub Free, the publishing source must be a public repository. Keep confidential
material, including pricing, contract terms, revenue figures, and anything patient-identifying, out
of this repository.

`.nojekyll` is present so GitHub serves the files directly instead of running a Jekyll build.

## Using a workbook

- **Compare with model answer** reveals the expected answer for that question.
- **I can teach this / Needs review** sets the mark and updates the counters at the top.
- **Print** produces a completed copy with every answer expanded, for an evaluator.
- **Clear all** wipes every answer and mark for that workbook on that device.

Answers are stored in the browser's local storage on the device being used. They are not sent
anywhere, do not sync between devices, and are cleared if the student clears browser data. Each
workbook uses its own storage key, so progress in one never overwrites the other.

## Editing content

Questions live in the `SECTIONS` array near the top of the `<script>` block in each workbook file.

```js
{ id:"cc3",
  q:"The question the student answers.",
  why:"Optional note on what the question is testing.",
  model:["First point of the model answer.","Second point."] }
```

Use `draft:true` instead of `model` for a prompt with no model answer, as in the Teach-back sections.

Two things to keep in sync when editing:

1. Question `id` values must stay unique within a file. Changing an existing `id` orphans any answer
   already saved under the old one.
2. The question totals in `index.html` are hardcoded in the `BOOKS` array. If you add or remove
   questions, update `total` there so the progress counts stay correct.

## Source material

- 0-50 Fundamentals deck and read-along transcript
- TrackX User Manual, 3-IFU-3029 Rev V
- Lateral LIF Surgical Technique, Rev G
- Lateral LIF Procedural Training deck and Lateral powered by TrackX deck

Where a workbook and a controlled document disagree, the controlled document is correct. One known
discrepancy has already been resolved in the content: the Aqua laser visualization for lateral is
**2.5 cm**, matching the training deck and the screenshot in the technique guide, not the 5 cm listed
in that guide's Software Settings text. That text is worth correcting at the source.
