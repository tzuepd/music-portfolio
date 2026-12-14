# COLOR PALETTE 

https://coolors.co/palette/0a0908-22333b-eae0d5-c6ac8f-5e503f

# AI Assistance & Design Technique Log

**Context:** Built the core Bootstrap grid, HTML structure, color palette, 
and responsive typography independently. Consulted AI specifically for advanced 
CSS visual effects that fall outside standard intro-level CSS techniques.

---

### 1. Non-Destructive Film Grain Overlay (CSS + Inline SVG)

* **Prompt Summary:** *"Without photo editing, can I add film grain to the hero 
image through CSS, or do I have to edit the image first?"*

* **What Was Achieved:** Implemented an inline SVG `<feTurbulence>` noise filter 
inside a `::after` pseudo-element layered over `.hero-style` using `mix-blend-mode: 
overlay` and `pointer-events: none`. Combined with a `linear-gradient` tint on 
`background-image`, this achieved a dimmed 16mm film texture directly in CSS 
without altering the source image file.

### 2. Subtitle-Style Typography Stroke

* **Prompt Summary:** *"How do I add an outline/border around the hero letters so 
it looks like retro movie subtitles?"*

* **What Was Achieved:** Applied `-webkit-text-stroke: 3px #111111` paired with `
paint-order: stroke fill` on `.hero-style h1` so the dark outline renders cleanly 
behind the `#F4C430` fill rather than eating into the letterforms.

### 3. Pure CSS Vinyl Record & Sleeve Graphic

* **Prompt Summary:** *"Can I make a vinyl record coming out of its sleeve using 
just HTML and CSS—using basic shapes and styling—that I can later animate with 
JavaScript?"*

* **What Was Achieved:** Constructed a multi-layered graphic using semantic `<div>` 
elements and CSS `z-index` stackin

* **Album Sleeve:** A square container (`z-index: 2`) with a subtle linear 
gradient, box-shadow, and an inner spine crease.

* **Vinyl Record:** A circular element (`border-radius: 50%`, `z-index: 1`) 
positioned behind the sleeve and offset with `transform: translateX()` via a 
CSS custom property (`--slide-out`) for future JS interactivity.

* **Surface Realism:** Layered a `repeating-radial-gradient` (for record grooves)
with a `conic-gradient` (for angled light reflection) and centered a styled label 
and spindle hole inside.

### 4. SVG Grain Tiling & Mobile Viewport Breakpoints (`@media`)

- **Prompt Summary:** *"How do I keep the SVG grain texture uniform across stacked 
containers of different heights, override Bootstrap's tab border color, and adapt 
the multi-column desktop layouts for narrow phone screens?"*

- **What Was Achieved:** Added fixed `background-size: 200px 200px` tiling to 
prevent vertical SVG distortion, scoped `.nav-tabs` border rules to match the 
`#C6AC8F` palette, and added a `@media (max-width: 991px)` stylesheet block 
(with final selector debugging on `.me-background`) to stack the `Me` bio card 
and text into a single mobile column while preserving the desktop grid.