# Icon Guidelines

## Introduction

If a picture is worth a thousand words, a well-designed icon is worth at least a hundred! These commonly used, often barely thought about, symbols are crucial in conveying a lot of information in a compact amount of space. The following documentation is meant to provide a framework for consistency, readability, and clarity of icons across the entirety of the FreeCAD ecosystem.

The following links describe the underlying theory behind these guidelines:

- [Aesthetic-Usability Effect](https://lawsofux.com/aesthetic-usability-effect/) -- Icons should be visually appealing to improve usability.
- [Cognitive Load](https://lawsofux.com/cognitive-load/) -- Minimize complexity to reduce cognitive load.
- [Jakob’s Law](https://lawsofux.com/jakobs-law/) -- Follow existing conventions for familiar user experience.
- [Law of Prägnanz](https://lawsofux.com/law-of-pr%C3%A4gnanz/) -- Strive for simple and memorable forms.
- [Law of Similarity](https://lawsofux.com/law-of-similarity/) -- Elements that look alike are seen as related. The same color and shape must mean the same function everywhere.
- [Law of Proximity](https://lawsofux.com/law-of-proximity/) -- Elements placed close together are seen as a group. Overlays belong to the symbol they sit beside.
- [Von Restorff Effect](https://lawsofux.com/von-restorff-effect/) -- The item that differs is the one remembered. Use accent color sparingly so it stands out.
- [Mental Model](https://lawsofux.com/mental-model/) -- Match how users already think about an operation, not how the software performs it.
- [Paradox of the Active User](https://lawsofux.com/paradox-of-the-active-user/) -- Users rarely read documentation or wait for tooltips. An icon must explain itself.
- [Recognition Rather Than Recall](https://www.nngroup.com/articles/recognition-and-recall/) -- Icons let users recognize a command instead of remembering its name. Clarity is the whole point.

### Terminology

The words **must** and **must not** are requirements. **Should** and **should not** are strong recommendations; deviations need a stated reason in the pull request.

Palette shades are always referred to by these five names and no others:

| Name | Use |
|---|---|
| **Highlight** | Lightest shade. Lit faces of 3D shapes (top). |
| **Neutral** | Base shade. All 2D fills; lit side faces of 3D shapes. |
| **Lowlight** | Shadowed faces of 3D shapes. |
| **Defining** | Interior defining lines on 3D shapes. |
| **Outline** | Single dark color for all outer outlines. |

### General rules for the design of FreeCAD icons

- Deviations from these guidelines are only allowed when absolutely necessary to maintain visual consistency/compatibility with the rest of the application.
- Color use should be minimal and intentional. It must not be relied upon to convey function. A good icon should be understandable even when drawn in grayscale.
- Color may be used to assist with logical grouping. Follow conventions found in existing icons.
- Icons must only use colors from the provided palette.
- Template and palette files for Inkscape are provided.
- Use of the FreeCAD logo within icons should be avoided.
- Gradients are only allowed as described below.
- Icons are simple communication tools; realism (skeuomorphism) is avoided.

## Icon Template and Zones

![](images/iconzones.png)

Icons are designed on a 24 pixel grid. Shown above are the general size and placement areas for use. These are used to help provide consistency in size, form and area across icons. Additionally, icons must respect a 2px blockout perimeter leaving a 20px functional area for designs. Violations of this protected area should be minimal, uncommon, and accepted into the project only under rare circumstances.

Rectangular icons can fill either of the yellow zones shown above. Primary focus should be to utilize the green square. Here are some simple examples of potential orientations:

![](images/orientation_examples.png)

### Keyline dimensions (24px master)

![](images/keylines.png)

| Keyline | Bounds (x, y, w, h) | Corner radius |
|---|---|---|
| Square | 3, 3, 18, 18 | 2 |
| Circle | center 12,12, Ø20 | -- |
| Portrait rectangle | 4, 2, 16, 20 | 2 |
| Landscape rectangle | 2, 4, 20, 16 | 2 |

Keylines give the *outer edge of the outline*. A shape that fills a keyline has its 1px outline inside these bounds.

## Pixel Alignment

Icons are viewed mostly at small sizes on standard-density displays, where any edge that falls between pixels renders as a soft, two-pixel blur. These rules keep edges crisp.

![](images/pixel_alignment.png)

- All horizontal and vertical edges must land on the pixel grid.
- Strokes with an **odd** width (1px, 3px) must be centered on half-pixel coordinates (x.5). Strokes with an **even** width (2px) must be centered on whole-pixel coordinates.
- Path-based (filled) outlines must have all horizontal and vertical edges on whole-pixel coordinates.
- No line, stroke or gap may be thinner than **1px** at the size being drawn.
- Objects must not use transforms (`transform="..."`) in the final SVG. Apply transforms to paths before saving so coordinates stay on-grid and auditable.
- Circles and arcs should have their extreme points (top, bottom, left, right) on the grid.
- Diagonals cannot be fully aligned. Use the pixel-friendly slopes in *3D Perspective Icons* wherever a diagonal is long enough to show stair-stepping.

### Sizes and masters

A single master cannot be pixel-aligned at every display size, because 16 and 24 do not share a whole-number multiple. Icons are therefore drawn as two masters:

![](images/size_families.png)

| Master | Exact multiples | Notes |
|---|---|---|
| **24px** (primary) | 24, 48 | Every icon must have a 24px master. |
| **16px** (small) | 16, 32, 64 | Drawn by hand from the 24px design, simplified. Required for icons that appear in tree views, menus or other 16px contexts. |

- A master is scaled only by whole-number factors. A 24px master must not be scaled to 16px, 32px or 64px.
- Sizes outside both families (20, 40, fractional HiDPI scale factors) may be scaled from the nearest larger master. These are not guaranteed to be pixel-crisp.
- The 16px master should drop detail rather than shrink it: remove secondary defining lines, merge small shapes, keep gaps at 1px minimum, and drop the gradient.
- The 2px blockout scales with the master: 2px at 24px, 1px at 16px.

## Anatomy of a FreeCAD icon

![](images/anatomy.png)

1. **Action Area** -- uses shades of a single palette color to accent the purpose/function represented.
2. **Closed Shape** -- must use a solid fill color.
3. **Outline** -- provides definition and contrast along the external perimeter of the icon and supports visibility against different background colors.
4. **Defining Line** -- used to provide form and definition to an icon.
5. **Gradient** -- provides subtle depth and visual connection between 2D and 3D icon symbols.

At actual size:

![](images/anatomy_pixels.png)

### Design rules for icon elements

#### Outline

- Outline must be 1px thick at every master size, drawn as a path-based shape or a stroke (path-based preferred).
- Outline must use the **Outline** color.
- Outline must fully cover the perimeter wherever the background meets edges of the icon.

#### Defining Lines

- Defining lines add visual clarity and necessary detail for icons.
- **3D icons:** use the **Defining** shade of the face color, 1px thick.
- **2D icons:** use the **Outline** color, 1px thick.
- Defining lines must not be thinner than 1px at the size being drawn. Half-pixel (0.5px) lines are only allowed in hand-tuned 48px artwork, where they render as one device pixel.

#### Closed Shapes

- Closed shapes must have a solid color fill. Closed shapes must not use color gradients.
- **2D icons:** use the **Neutral** shade.
- **3D icons:** use **Highlight**, **Neutral** and **Lowlight** for shading as described in *3D Perspective Icons*.

#### Action Area

- This is a color splash used to accent, but not define, the purpose of a function.
- An icon should use only one accent color. Mixing multiple accent colors (i.e. green and red tones together) in a single icon should be avoided wherever possible.

#### Gradient

- The gradient must only be applied as an overlay clipped to the outer silhouette of the icon. This provides visual connectedness between 2D and 3D icon elements by adding subtle depth.
- The gradient runs vertically across the height of the graphic:
  - stop 0 (bottom): **Outline** color, 100% opacity
  - stop 0.5 (middle): **Gray Highlight**, 0% opacity
- The overlay object must be set to 25% opacity.
- The gradient must be omitted from 16px masters, where it reads as noise.

### 3D Perspective Icons

- 3D perspectives should only be used for functions not easily indicated by a simple 2D shape.
- 3D icons must be drawn on a **2:1 pixel axonometric grid**: receding edges run 2px across for every 1px up or down (about 26.57°). Vertical edges stay truly vertical.

![](images/axonometric.png)

- A 2:1 slope steps exactly one pixel per two, so it renders as a clean, regular stair instead of the irregular blur produced by arbitrary angles.
- Place vertices so that vertical edges fall on x.5 when stroked 1px, and choose face widths that are multiples of 2px so receding edges end on the grid.
- Inkscape axonometric grid settings: Spacing Y = 1.0; Angle X = 26.565; Angle Z = 26.565. This grid is present but disabled in the provided template.
- Lighting and shading must assume a light position above and to the right of the object:
  - top faces: **Highlight**
  - right-facing faces: **Neutral**
  - left-facing faces: **Lowlight**

### 2D Perspective Icons

- 2D icons must have no perceived shading outside of the prescribed gradient above.
- 2D icons must only use the **Neutral** shade of any color from the palette.
- 2D icons should use only one or two colors: gray plus a single accent color as needed.

### 2D Line Art Icons

- Line art icons are an exception. They represent functions that only work on lines or curves, which are not easily represented with a standard closed shape.
- A line art stroke is built as a 2px **Gray Neutral** core with a 1px **Outline** on each side, for 4px total width. The outline ensures portability across different colored backgrounds.
- The 2px core must be centered on whole-pixel coordinates; the outer edges of the 4px line then fall on the grid.

## Color Palette

![](images/palette.png)

| Color | Highlight | Neutral | Lowlight | Defining |
|---|---|---|---|---|
| Gray | `#EAEEF2` | `#DEE2E6` | `#D1D5D9` | `#ADB5BD` |
| Blue | `#92CDFC` | `#74C0FC` | `#55B3FC` | `#339AF0` |
| Red | `#FFBDBD` | `#FFA8A8` | `#FF9494` | `#FF6B6B` |
| Purple | `#C9B6FC` | `#B197FC` | `#9978FC` | `#845EF7` |
| Green | `#A4EFAF` | `#8CE99A` | `#73E382` | `#51CF66` |
| Yellow | `#FFE685` | `#FFE066` | `#FFDA47` | `#FCC419` |
| Orange | `#FFCD99` | `#FFC078` | `#FFB55C` | `#FF922B` |
| **Outline** | `#495057` | | | |

### Color meaning

Color supports meaning; it never carries it alone. The shape of the icon must still communicate the function in grayscale. When an icon fits more than one meaning, use the color for the *result* of the action.

**Gray** -- must be the primary color found in icons. For monochromatic icons, **Gray Neutral** should be the only fill color used.

**Blue** -- must be the color used for actions that add or subtract from 3D shapes (i.e. Pad, Pocket, Boolean operations). Blue marks the solid that results from the feature.

**Green** -- creation and confirmation. Used for the *Add* overlay, for creating new objects, and for valid or successful states.

**Red** -- removal and error. Used for the *Remove* and *Delete* overlays, for cancel actions, and for invalid or failed states.

**Yellow** -- attention. Used for the *Warning* overlay and for selection or highlight actions.

**Purple** -- references. Used for links, datums, expressions, and other objects that point to something else rather than being geometry themselves.

**Orange** -- modification. Used for actions that edit or transform existing objects (i.e. move, rotate, edit placement) without creating or removing anything.

- A workbench may not claim a color as its identity. Colors describe *what an action does*, not *where it lives*, so the same action reads the same way in every workbench.
- Red and green must not appear in the same icon. Many users cannot tell them apart, and their meanings are opposites.

## Overlays

Many FreeCAD commands share a base symbol and differ only by what they do to it (add, remove, link, and so on). These differences are shown with a small, standard overlay so a user learns each one once and recognizes it everywhere.

![](images/overlays.png)

![](images/overlay_zone.png)

- Overlays are placed in the **bottom-right** corner, inside a 10px × 10px zone (x 12–22, y 12–22 on the 24px master).
- The standard overlay is a 9px circle: **Neutral** fill of its color, 1px **Outline**, and a 1px **Outline** glyph centered on half-pixel coordinates.
- A 1px gap must separate the overlay from the base symbol. Cut the gap out of the base symbol; do not paint it with a background color, since the icon must work on any background.
- An icon must carry no more than one overlay.
- The base symbol should leave the overlay zone as clear as practical, so it stays recognizable when the overlay is added.

| Overlay | Color | Glyph |
|---|---|---|
| Add / create | Green | plus |
| Remove | Red | minus |
| Delete | Red | × |
| Link / reference | Purple | arrow pointing up-right |
| Edit | Orange | pencil |
| Warning | Yellow | ! |

On the 16px master, the overlay zone is 7px × 7px (x 8–15, y 8–15), the circle is 7px, and the glyph is reduced to its simplest form.

## Line Style

- Outlines must use **round joins**. Line art icons must use **round caps**.
- Defining lines on 3D faces use **butt caps**, ending exactly at the outline.
- Corner radius for closed shapes:
  - **2px** for shapes larger than 8px in both directions
  - **1px** for smaller shapes
  - **0** for faces of 3D objects, which meet at sharp corners
- Gaps between separate shapes must be at least 1px at the size drawn.

## Backgrounds and States

FreeCAD runs on light and dark themes, and Qt automatically creates a faded "disabled" version of every icon. An icon must survive all of these without changes.

![](images/background_test.png)

Before submitting, check every icon at actual size against:

- a light background (`#FFFFFF`)
- a mid-gray background (`#C8CDD2`)
- a dark background (`#3C4045`)
- the darkest background (`#1E1F22`)
- a grayscale conversion

On dark backgrounds the **Outline** blends in, so the silhouette must stay readable from the fills alone. Avoid relying on thin outline-only details near the edge of the icon.

## Simplifying for 16px

The 16px master is a redraw, not a reduction. Keep the idea; remove the detail.

- Keep the overall silhouette and proportions of the 24px design.
- Remove secondary defining lines first, then merge small shapes.
- Remove the gradient.
- Any detail that cannot be shown with at least 1px of line and 1px of gap must be dropped, not shrunk.
- 3D icons may use a reduced 2:1 cube with fewer visible faces of detail.

## File Format

Final icons are delivered as plain, hand-checkable SVG.

- Each file contains one icon.
- The root element must use `width="24" height="24" viewBox="0 0 24 24"` (or `16` for the 16px master).
- Save as **Plain SVG** or **Optimized SVG** from Inkscape. Inkscape and Sodipodi namespaces, editor metadata, guides and hidden layers must be removed.
- No transforms, embedded raster images, text or fonts, filters, blur, or masks. Convert text to paths.
- Colors must be written as hex values from the palette.
- Gradient and other `id` values must be prefixed with the file name (i.e. `PartDesign_Pad_gradient`) so icons can be combined in sprite sheets without collisions.
- Each file must include license metadata matching the FreeCAD project license (LGPL-2.1-or-later).

### Naming

- The file name must match the FreeCAD command or object name it represents, as already used in the source tree (i.e. `PartDesign_Pad.svg`, `Sketcher_ConstrainDistance.svg`).
- 24px masters are stored in the existing icon folder for the workbench.
- 16px masters use the same name and are stored in a `16/` subfolder beside them.

## Examples

Short, concrete examples speak louder than rules. Every rule above should eventually have a matching **Do** and **Don't** pair here, drawn at actual size.

| Do | Don't |
|---|---|
| Center 1px strokes on half-pixels. | Center 1px strokes on whole pixels. |
| Use one accent color. | Combine red and green in one icon. |
| Redraw the icon at 16px. | Scale the 24px icon down to 16px. |
| Cut a 1px gap around an overlay. | Paint the gap with white. |
| Let shape carry the meaning. | Rely on color alone. |
