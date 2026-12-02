# Website Templates — The Design Collection

Ten distinctive, responsive website concepts for presenting design options to customers. Start with the gallery, explore a style, and prepare a project brief from the selected demo.

Built with **HTML, CSS, and vanilla JavaScript**. No dependencies, build step, external fonts, or remote images are required.

## Explore the collection

| Template | Concept brand | Visual direction | File |
| --- | --- | --- | --- |
| 01 · Brutalism | RAW® STUDIO | Acid yellow, bold typography, hard borders | [01-brutalism.html](01-brutalism.html) |
| 02 · Minimalism | form & field | Generous space, serif type, natural tones | [02-minimalism.html](02-minimalism.html) |
| 03 · Liquid Glass | aura | Translucent panels, gradients, layered light | [03-liquid-glass.html](03-liquid-glass.html) |
| 04 · Maximalism | MORE! | Expressive colour, oversized type, playful shapes | [04-maximalism.html](04-maximalism.html) |
| 05 · Bento Grid | mosaic. | Modular tiles and organized content | [05-bento-grid.html](05-bento-grid.html) |
| 06 · Spatial UI | ORBIT | Perspective, depth, floating panels | [06-spatial-ui.html](06-spatial-ui.html) |
| 07 · Skeuomorphism | THE ANALOG ROOM | Material-inspired textures and tactile details | [07-skeuomorphism.html](07-skeuomorphism.html) |
| 08 · Neomorphism | softly | Soft shadows, sculpted surfaces, an interactive slider | [08-neomorphism.html](08-neomorphism.html) |
| 09 · Claymorphism | jellybean | Rounded forms, pastel colours, soft dimensional artwork | [09-claymorphism.html](09-claymorphism.html) |
| 10 · Premium Mixed | ATELIER / NOIR | Editorial typography, restrained colour, dimensional accents | [10-premium-mixed.html](10-premium-mixed.html) |

[Gallery entry point: index.html](index.html). GitHub file links display source; download the repository and open the files in a browser to view the designs.

## Quick start

### Open directly

1. Download the repository ZIP and extract it, or clone it:

   ```sh
   git clone https://github.com/dhairyamittal28106-alt/Website-Templates.git
   cd Website-Templates
   ```

2. Open `index.html` in a modern browser.
3. Filter by **Bold**, **Calm**, **Modern**, or **Tactile**, then open a demo.

Each numbered HTML file is self-contained and can be opened independently. Keep `index.html` alongside it if you want the gallery links to work.

### Optional local server

With Python installed, run this from the repository folder:

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000>. Stop the server with `Ctrl+C`.

## Included features

- A customer-facing gallery with category filters and style previews.
- Ten complete landing-page concepts with responsive layouts.
- Embedded CSS artwork, styles, and scripts for offline use.
- Section navigation and expandable FAQ content.
- Inquiry dialogs with required fields and email-format validation.
- WhatsApp and email inquiry options with prefilled project details and selected design style.
- Keyboard focus styles and reduced-motion CSS support.

## Inquiry flow

Select **Choose this style** (or the main inquiry button), enter project details, then choose **Enquire on WhatsApp** or **Email me**. Both options prefill the selected style, name, email address, and project description.

- **WhatsApp:** opens a conversation with **+91 9872428500**.
- **Email:** opens a draft addressed to **dhairyamittal28106@gmail.com**, with a subject identifying the selected style.

The customer reviews and sends the message in WhatsApp or their email app. WhatsApp requires internet access; the email option requires a configured email handler.

The website does not send messages automatically or store inquiry submissions. The contact options hand off to WhatsApp or an email app; no form backend is required. All brands, projects, and marketing copy are illustrative.

## Customize a template

Open the relevant HTML file in a text editor:

1. Change the `<title>` and description metadata.
2. Replace the concept brand, headings, project names, and copy.
3. Edit the `:root` variables near the beginning of the `<style>` element:

   ```css
   :root {
     --bg: #f6f6f3;
     --ink: #202522;
     --accent: #d7e7b7;
     --line: #d9ded8;
   }
   ```

4. Adjust the template-specific CSS following the shared base rules. Some artwork and effects use their own literal colour values.
5. Replace concept illustrations with client assets where appropriate.
6. To change the recipient, update the WhatsApp number in the `wa.me` URL and the email address in the `mailto:` URL inside each template script.
7. Check desktop and phone layouts, keyboard navigation, contrast, and form behaviour after changes.

Changes to one HTML file do not propagate to other templates. This is intentional so each demo can be shared and customized independently.

## File structure

```text
Website-Templates/
├── index.html                 # Gallery and style filters
├── 01-brutalism.html
├── 02-minimalism.html
├── 03-liquid-glass.html
├── 04-maximalism.html
├── 05-bento-grid.html
├── 06-spatial-ui.html
├── 07-skeuomorphism.html
├── 08-neomorphism.html
├── 09-claymorphism.html
├── 10-premium-mixed.html
├── README.md
├── README.txt                 # Short offline usage guide
└── LICENSE
```

## Hosting

Serve the repository root on any static host. There is no build command; `index.html` is the entry point. Upload all HTML files together to preserve navigation between the gallery and demos.

These files are ready for static hosting, but pushing them to GitHub does not itself enable a live website.

## Verification

The initial collection was checked for local HTML links, section targets, viewport metadata, and JavaScript syntax across all eleven pages. Gallery filtering and an inquiry dialog were also checked in a browser. This is not an exhaustive cross-browser or accessibility audit.

Use a modern browser for CSS effects such as `backdrop-filter` and native `<dialog>` support. The collection uses visual effects to demonstrate design directions; it does not implement account systems, checkout, analytics, or product dashboards.

## License

[MIT](LICENSE) — Copyright (c) 2026 Dhairya Mittal. Preserve the license notice when distributing copies or substantial portions of the software.
