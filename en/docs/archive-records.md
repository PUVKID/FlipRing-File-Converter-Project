# FlipRing archive and source records

[Project overview](../README.md) · [English revision index](REVISION_INDEX.md) · [Korean archive index](../../docs/REVISION_INDEX.md)

Browse the file inventory in Korean: [part 1](../../docs/source-materials/001.md) · [part 2](../../docs/source-materials/002.md). Bytes and checksums describe the preserved records. Entries marked as current public files link to copies whose contents differ from the archived record.

Read by level · [1 Beginner](#user-content-reading-level-1) · [2 Explorer](#user-content-reading-level-2) · [3 Practitioner](#user-content-reading-level-3) · [4 Advanced](#user-content-reading-level-4) · [5 Expert](#user-content-reading-level-5)

<a id="reading-level-1"></a>

## LEVEL 1 · Beginner

These records explain how a design or delivery decision was documented. The six named before-change snapshots preserve material from a working point. The delivery record, published source comparison, and working materials each have a separate scope. The revision index lists the numbered releases.

<a id="reading-level-2"></a>

## LEVEL 2 · Explorer

| Record type | Where to start | What to look for |
| --- | --- | --- |
| Before-change snapshot | Its Korean description and comparison | UI code and preserved checks for the named behavior |
| Delivery or source comparison | The dated baseline and file comparison | The files and conditions covered at the time |
| Separate working materials | The public file inventory and archive-member map | Which source files and documents were preserved |

<a id="reading-level-3"></a>

## LEVEL 3 · Practitioner

<a id="archive-soft-design"></a>

### Before the soft-design changes

Trace the tray and circular menu separately from the PDF/OCR panel. Distinguish the start action and busy indicator from the completed output.

[Korean record](../../docs/versions/부드러운디자인-작업전.md) · [Comparison, Korean](../../docs/revision-audit/부드러운디자인-작업전.md)

<a id="archive-button-motion"></a>

### Before the button-motion changes

Follow hover, press and keyboard focus. Track where the click is handled and distinguish animation frames from requests to start work.

[Korean record](../../docs/versions/버튼모션-작업전.md) · [Comparison, Korean](../../docs/revision-audit/버튼모션-작업전.md)

<a id="archive-combo-box"></a>

### Before the combo-box changes

Separate format selection by mouse or keyboard from wheel scrolling. Check when the control commits a new output format.

[Korean record](../../docs/versions/콤보-작업전.md) · [Comparison, Korean](../../docs/revision-audit/콤보-작업전.md)

<a id="archive-tab-rendering"></a>

### Before the tab-rendering changes

Compare the page that draws during a switch against the page that receives input. Use the recorded runtime evidence for any claim about ghosting.

[Korean record](../../docs/versions/탭잔상-작업전.md) · [Comparison, Korean](../../docs/revision-audit/탭잔상-작업전.md)

<a id="archive-hover-contrast"></a>

### Before the hover-contrast changes

Compare text, icon and border visibility at rest and on hover. Check focus, pressed, selected and disabled states separately.

[Korean record](../../docs/versions/호버대비-작업전.md) · [Comparison, Korean](../../docs/revision-audit/호버대비-작업전.md)

<a id="archive-internal-motion"></a>

### Before the internal-motion changes

Use the 1.4.0 comparison to read the Studio UI addition, app and PDF panel changes, GUI tests and packaging. Separate the selected task from the animation.

[Korean record](../../docs/versions/내부모션-작업전.md) · [Comparison, Korean](../../docs/revision-audit/내부모션-작업전.md)

<a id="archive-delivery"></a>

### Earlier 1.11.0 delivery record

Use the dated verification sections. The recorded delivery sizes and hashes describe that package and its checks.

[Korean record](../../docs/versions/최종.md) · [Comparison, Korean](../../docs/revision-audit/최종.md)

<a id="archive-source"></a>

### Published source comparison

Read the public baseline and examined source candidate from the time of the comparison before attributing results to a later version.

[Korean record](../../docs/revision-audit/현행소스.md) · [Comparison, Korean](../../docs/revision-audit/현행소스.md)

<a id="archive-preserved-materials"></a>

### Separately preserved working materials

Use the public file inventory and archive-member map. Keep product code, test helpers, maintenance and packaging tools in their recorded roles.

[Korean record](../../docs/SOURCE_MATERIALS.md) · [Comparison, Korean](../../docs/2026-11-02_공개반영재개검증.md)

<a id="reading-level-4"></a>

## LEVEL 4 · Advanced

Review widget state and operation independently. A visual transition can change while the selected format, the page receiving input, and the conversion count stay the same. Check the source and associated GUI action together. Use a recorded runtime check for claims about behavior in a specific build.

<a id="reading-level-5"></a>

## LEVEL 5 · Expert

Start with the recorded revision or comparison baseline. Match the path, size and SHA-256 where the inventory provides them. Consult the [public file inventory](../../docs/source-materials/files.json) and [public archive-member map](../../docs/source-materials/archive-members.json) for provenance. A match identifies a file in that record. Run results and release readiness depend on the documented environment, available dependencies and checks for that release.
