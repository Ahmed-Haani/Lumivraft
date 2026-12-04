# Lumivraft 3.0

Lumivraft is a static creative workspace. index.html contains the page shell and overview template. css/workspace.css contains the visual styling. js/app.js handles navigation and transfers, js/overview.js handles the gallery and interactive gradient poster, and js/core.js holds shared editor utilities. Each editor lives in js/editors/. The QR encoder and favicon live in js/vendor/ and assets/. Images are processed by the browser. Theme and favorite preferences use local storage. Uploaded images and editor sessions stay in memory.

## Run and deploy

Extract the ZIP, then open index.html in a modern desktop or mobile browser. Use the tool library to open an editor. Export your work before closing a tool, or choose **Send to tool** when continuing in a compatible editor. Browser Back and Forward navigate between editors.

For static hosting, upload the extracted project files together, keeping their relative paths. For GitHub Pages configured to publish a branch, put the project files in the selected branch and publishing folder. For a static-host upload, upload the whole extracted folder. No build command, environment variables, backend, or API keys are required. The hosted ChatGPT preview is private and requires the owner's sign-in. A self-hosted copy opens directly.

## Included features

| Workspace | Available controls and outputs |
| --- | --- |
| Overview | Search by name or description, category filters, persistent favorites, empty states, responsive gallery, settings, graphite, light and OLED themes, downloadable source |
| Editor | Dedicated routes, back navigation, local previews, reset, undo and redo for property fields, fullscreen where the browser permits it |
| ImageLab | File picker and drag-and-drop, brightness, contrast, saturation, exposure, blur, sepia, grayscale, hue, 90-degree rotation, horizontal and vertical flips, four centered crop ratios, output scaling, original comparison slider, PNG, JPEG and WebP export with lossy quality control |
| Mockup Studio | Screenshot upload, two-color background, padding, corner radius, frame title where displayed, browser, minimal, phone, tablet, laptop, desktop, Polaroid, window, floating, square social and website frames, 1200 × 800 PNG |
| MotionLab | Custom transforms, fade, fade out, four slide directions, bounce, pulse, spin, shake, flip, swing, float, zoom, blur reveal, wobble, elastic and reveal presets. Duration, delay, rotation, scale, horizontal travel, easing, direction, pause, resume, restart, CSS and Web Animations JavaScript |
| PaletteLab | Extract colors from a local image, generate random or harmonious palettes, choose three to eight swatches, lock and edit individual colors, view HEX, RGB and HSL, copy a color or palette, foreground/background contrast checks, CSS variable and PNG exports |
| Gradient Studio | Two-stop linear, radial and conic gradients, angle for directional gradients, live preview, copy CSS, 1920 × 1080 PNG export |
| QR Studio | Text and URL, email, phone, WPA Wi-Fi credentials, basic name-only contact card, foreground and background colors, four error correction levels, 600 × 600 PNG export |
| Typography Lab | Heading and body font pairing, custom heading, size, tracking, text color, shadow, glow or outline, live preview, copy CSS. Fonts use the device's installed fonts |
| Background Remover | Click to sample a background color, tolerance and edge softness, manual erase and restore brushes, adjustable brush size, clear strokes, checkerboard transparency preview, transparent PNG export |
| Brand Kit | Brand name, tagline, primary, accent and background colors, brand font, identity board with swatches and type specimen, PNG and CSS variables |
| GlassLab | Frosted, tinted and neumorphic cards, surface color, opacity, backdrop blur, border width and color, radius, shadow depth, CSS and HTML examples |
| ButtonLab | Editable label, solid, gradient, outline, glass and raised styles, background, border and text colors, border width, radius, font size, horizontal and vertical padding, shadow, hover lift, click scale and transition duration, CSS and HTML examples |

## Compatible transfers

| From | To | Data |
| --- | --- | --- |
| ImageLab | Background Remover, Mockup Studio, PaletteLab | Current edited canvas including alpha |
| Background Remover | ImageLab, Mockup Studio, Brand Kit | Processed image including transparency |
| PaletteLab | Brand Kit, Typography Lab | First two swatches for branding or first swatch for heading color |
| Typography Lab | Brand Kit | Heading font and color |
| Gradient Studio | GlassLab, ButtonLab | Generated CSS gradient |
| GlassLab | ButtonLab | Preview background |

## Current limits

- Editors process one image at a time. ImageLab caps the longest edge at 4096 px and Background Remover at 1800 px. ImageLab crop uses a centered preset. The comparison shows the unfiltered image with the same geometry.
- Undo and redo cover property fields. Tool navigation releases the editor session. File replacements, palette generation, locks, brush strokes and transfers do not have independent history.
- Mockup output uses a fixed canvas. Perspective transforms, multi-device scenes, custom image backgrounds and arbitrary device positioning remain open.
- MotionLab uses preset keyframes. A draggable timeline, hover triggers and custom keyframe editing remain open.
- Gradients use two colors and a fixed wallpaper size. Mesh, texture, extra stops and animated wallpaper exports remain open.
- QR codes use square modules and a quiet zone. Logo embedding, styled corners, variable dimensions and SVG export remain open. Use a dark foreground and light background and test the intended printed size.
- Typography scale generation, 3D and gradient text, social and business-card brand layouts, full brand guidelines, advanced glass shadow controls and button icon selection remain open.
- Color-based removal works best against a uniform background. Manual brushes refine the result. Automatic subject segmentation and replacement-background compositing are future work.
- The palette contrast calculation evaluates a pair of solid colors. It does not audit a complete page.

## Verification and future work

The page JavaScript passed a syntax check. Desktop browser checks covered the overview, opening all 11 editors, directory search and favorites, palette generation, the contrast readout, sending palette colors to Brand Kit, passing gradients through GlassLab and ButtonLab, and initiating a QR PNG download. Physical phone scanning, every image export and brush combination, full keyboard accessibility, and device-specific rendering still need testing.

Future development can add batch image jobs, editable animation keyframes, richer mockup compositions and optional sign-in for cloud project storage. Keep guest tools usable separately from any future account integration.


## Project download

The hosted footer offers the project ZIP. To serve the same download on your own host, put an unchanged copy of Lumivraft-Project.zip beside index.html. When opened directly from disk, the footer opens this guide.
