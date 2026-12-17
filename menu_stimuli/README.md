# Team E – Menu design source and food images

Part of the Team E reproducibility package. Menu A = Maison Vigne, Menu B = Casa Verde.
Dish codes: A1 Melon & Prosciutto, A2 Steak & Mash, A3 Berry Sorbet, B1 Caprese Salad, B2 Veggie Burger, B3 Tiramisu.
The exported images (PNG, 1920 x 1080) are in `stimuli_png/`: 4 stimuli shown to participants (`Menu_A_AI_left`, `Menu_A_AI_right`, `Menu_B_AI_left`, `Menu_B_AI_right`) and 4 AOI reference images (`_AOI`, same images with the 7 AOIs drawn on top; not shown to participants). Full details in `stimuli_documentation.pdf`.

## Figma

Figma version of the menus: https://www.figma.com/design/YdgnJ9wgdkIGnQTcf5fvWp/Team-E---Restaurant-Menu. To keep a copy that does not depend on the Figma account, the SVGs in `menu_figma_svg/` import into Figma as editable layers.

## menu_design_source/

The menus were not made in Figma. They were built as an HTML/CSS design canvas ("Team E – Menu stimuli") and exported to PNG from there; the Figma file was later created by importing the SVGs below.

| File | Artboard |
|---|---|
| `Main.dc.html` | Menu A (Maison Vigne), AI images left. Holds the full layout, dish texts, prices and image paths for Menu A |
| `Menu1_Real_AI.dc.html` | Menu A, AI images right (reuses `Main` with `ai-side="right"`) |
| `Menu1_AI_Real_AOI.dc.html`, `Menu1_Real_AI_AOI.dc.html` | Menu A with AOI boxes drawn on top |
| `Menu2.dc.html` | Menu B (Casa Verde), AI images left. Full layout for Menu B |
| `Menu2_Real_AI.dc.html`, `Menu2_AI_Real_AOI.dc.html`, `Menu2_Real_AI_AOI.dc.html` | Menu B variants as above |
| `canvas.json` | Position and size of each artboard on the canvas |

To edit: change the text, prices or layout in `Main.dc.html` / `Menu2.dc.html`; all variants update from those two files. Image paths point to `../food_images/`, so swapping an image file changes the menu. Fonts (Google Fonts): Menu A uses Cormorant Garamond and Source Sans 3; Menu B uses DM Serif Display and DM Sans. Background #E9E9E6.

Note: the `.dc.html` files use the canvas's template runtime (`support.js`, not included), so a browser will not render them on their own. All layout values (sizes, colours, spacing, AOI positions) can be read directly from the files.

## menu_figma_svg/ (editable in Figma)

The same 8 images (4 stimuli + 4 AOI references) as editable vector files, one per PNG (`Menu_A_AI_left.svg` = `Menu_A_AI_left.png`, etc.). Rendered side by side with the PNG stimuli, they are pixel-identical apart from anti-aliasing.

1. Install the fonts in `menu_figma_svg/fonts/` first (double-click each .ttf), otherwise Figma substitutes another font.
2. In Figma, drag the .svg onto the canvas (or File > Import).
3. Each file is a 1920 x 1080 frame with the groups Background, Question, Left menu, Right menu (and AOIs in the `_AOI` files). Every text line is an editable text layer; images are embedded and sit in rounded masks, so they can be swapped with Figma's image fill.

Text is stored line by line (as it wrapped in the stimuli), so after editing a description you may need to rejoin the lines. Card shadows are SVG filters and may be dropped or simplified on import.

## food_images/

All images are 1024 x 1024 px JPEG.

**1_final_AI/** – the six AI images used in the stimuli, after brightness and saturation matching (see Stimulus Documentation, "Post-processing and image matching").

**2_final_authentic/** – the six Unsplash photographs used in the stimuli, cropped to square (sources and photographers in the Stimulus Documentation).

**3_AI_processing_steps/** – the selected AI image before matching (`_raw`) and intermediate steps (`_step1`, `_step2`). The raw file exists for A2, A3 and B1 (brightness/saturation match the "AI, raw" values in the documentation). For A1, B2 and B3 only an intermediate, already brightness-adjusted version was kept.

**4_AI_rejected_attempts/** – AI generations that were not used. `_adjusted` / `_recropped` files are processed copies of the same generation, not new generations.

| Dish | Generations (doc) | Final | Rejected files here |
|---|---|---|---|
| A1 Melon & Prosciutto | 2 | 1 | attempt1 (made for the earlier photo) |
| A2 Steak & Mash | 2 | 1 | attempt1 (props, sharp background) |
| A3 Berry Sorbet | 3 | 1 | attempt1 (too dark/magenta), attempt2 (too light) |
| B1 Caprese Salad | 1 | 1 | – |
| B2 Veggie Burger | 5 | 1 | attemptA, attemptB (for the earlier photo), attemptC (second burger in background) |
| B3 Tiramisu | 6 | 1 | attemptA–C (for the earlier photo: framing/plate), attemptD (for the new photo) |

17 of the 19 documented generations are included. One veggie burger and one tiramisu attempt were never stored in the design file, so they are not available.

**5_authentic_earlier_versions/** – photographs that were replaced during stimulus development (A1, B2, B3), the B2 photo with the text on the paper removed, and the A2 photo before the tighter crop.

## Licences

- Authentic photographs: Unsplash License (https://unsplash.com/license); photographers credited in `stimuli_documentation.pdf`.
- AI images: generated by Team E with ChatGPT (OpenAI); outputs owned by the creators under OpenAI's Terms of Use.
- Fonts (Cormorant Garamond, Source Sans 3, DM Serif Display, DM Sans): SIL Open Font License 1.1.
- Menu design and SVGs: Team E, Interactive Information Visualization HS2026, University of St.Gallen.
