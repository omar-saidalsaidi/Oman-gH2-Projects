# Oman-gH2-Projects

## نسيج عُمان — Fiber, Wool & Silk Thread Storytelling

`oman-flag-threads/index.html` is a self-contained, 40-second vertical (9:16, 1080×1920) motion experience celebrating the Omani flag and national identity. Open the file in any modern browser; nothing needs to be built.

- 5 procedurally rendered Canvas scenes linked by Z-axis push-through morphs: the Omani flag embroidered into burlap with chunky twisted yarn cords, which lift in a macro shot with depth-of-field blur → crimson Wahiba dunes + Nizwa Fort in yarn → emerald Jabal Akhdar terraces, silk palms & falaj → frankincense smoke coalescing into a silk dove → woven flag of Oman with the hollow calligraphic outro, then a closing card crediting the student (عبدالعزيز بن عمر السعيدي · الصف الأول · مدرسة الريان للتعلم الأساسي).
- Arabic RTL captions (IBM Plex Sans Arabic, Aref Ruqaa), a synthesized Web Audio soundtrack with a mute toggle, a scrubbable progress bar, and Play/Pause/Replay controls.
- **Download Video** (حفظ الفيديو): records the full 40 s as a clean 1080×1920 video (canvas, burned-in captions and soundtrack, no player controls) with `MediaRecorder` and saves it as MP4 (H.264) where the browser supports it, otherwise WebM. Recording runs in real time, so keep the tab visible.
- **Video prompts drawer**: frame-accurate Midjourney v6 (`--ar 9:16`) start/end keyframe prompts and Kling AI / Runway Gen-3 image-to-video and bridge prompts, with Copy, Copy all, Markdown and JSON export. The same content is in [`oman-flag-threads/PROMPTS.md`](oman-flag-threads/PROMPTS.md).

Keyboard: `Space` play/pause · `R` replay · `M` mute · `P` prompts.

## مغامرة الهيدروجين الأخضر — Green Hydrogen Kids' Game

`green-hydrogen-game/index.html` is a self-contained interactive game for children under 14 about green hydrogen, in **Arabic and English** (switch with the language button, or open with `?lang=en`). It works on phones, tablets and computers; nothing needs to be built.

Hydro, a friendly H₂ molecule, guides players through four stations, each worth up to 3 stars, at one of **three levels**:

| | Beginner (6–8) | Explorer (9–11) | Expert (12–14) |
|---|---|---|---|
| "Did you know?" facts | 3 short, simple facts per station | 4–6 facts per station, several about Oman | Explorer facts plus equations and figures (2H₂O → 2H₂ + O₂, Oman's IEA targets, ammonia at −33 °C, hydrogen steelmaking) |
| End-of-station question | 4 basic questions | 4 questions on "why green", liquefaction, ammonia, fuel cells | 4 questions on the 2:1 ratio, low density, Oman's export form, CO₂ in steel |
| Production | 8 H₂, no clouds | 12 H₂, clouds every 9 s | 16 H₂, clouds every 6 s, costlier electrolysis |
| Storage: green zone / speed | 640–760 bar, −259 to −247 °C, slow | 660–740 bar, −258 to −248 °C | 680–720 bar, −257 to −250 °C, fast |
| Transport: pipe puzzle, quiz | 3×4, 2 questions | 4×5, 3 questions | 5×6, 4 questions |
| Use: places to power | 3 | 4 | 5 (adds a night-time power station) |

Each level keeps its own stars. Progress (level, stars, language, name) is saved in the browser and restored when the page is reopened.

1. **Production**: tap the sun and the wind turbine to make clean electricity, then run the electrolyser to split water into H₂ and O₂. Tapping the gas plant teaches grey vs green hydrogen.
2. **Storage**: press and hold to compress hydrogen to 700 bar, then cool it to −253 °C until it turns liquid.
3. **Transport**: rotate pipe pieces (a new random layout every time) to connect the plant to the city, then choose pipeline, truck or ship.
4. **Use**: solve riddles to send hydrogen to a fuel-cell bus, a green-steel plant, a farm, a ship and a power station, then see how a fuel cell works.

**Certificate**: an A4 landscape certificate (green and gold, name, level, stars, date, certificate number) that can be saved as PNG, saved as a print-ready PDF, or printed directly.

**Share**: the Share button shows a QR code to scan with a phone, a copy-link button and a WhatsApp link. The QR code points to the page's own address when it is hosted (for example GitHub Pages at `https://omar-saidalsaidi.github.io/Oman-gH2-Projects/green-hydrogen-game/` once this folder is on `main`), to that GitHub Pages address when the file is opened locally, and to the published artifact inside the Claude viewer.

**Offline**: jsPDF, QRCode.js and the two fonts are bundled in `green-hydrogen-game/vendor/` (licences in `vendor/LICENSES.txt`), so the game, the QR code and the certificate work without an internet connection.

**Review**: `green-hydrogen-game/REVIEW-AR.md` is the Arabic test and science review report (what was tested, how, results, fixes and open items).
