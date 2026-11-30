<div align="center">

# ✨ DxO PureRAW: Neural RAW Refinement & Batch Conversion — Video Tool

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://eren-mrdnoglu.github.io/dxo-pureraw/)

[![status](https://img.shields.io/badge/Status-Active-2ea44f?style=social&labelColor=0d1117)]() [![downloads](https://img.shields.io/badge/Downloads-1.2K-e11d48?style=social&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/Platform-Windows_10_%2F_11-f43f5e?style=social&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/Powershell-Script-be123c?style=social&labelColor=0d1117)]()

</div>

---

DxO PureRAW slides into a RAW workflow before the main editor ever opens a file, turning noisy, optically imperfect captures into clean linear DNGs through deepPRIME neural denoising, matched optical module corrections, and lens-specific sharpness profiles. Batch conversion queues folder after folder of RAW frames and writes finished outputs to a target destination, so large shoots move through pre-processing without babysitting. This page maps the configuration paths, batch settings, and output behavior that keep a Windows 10/11 photo station running predictably, frame after frame.

## 📋 System Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

DeepPRIME neural denoising reads the grain structure of each frame and rebuilds clean luminance and chroma detail at high ISO, so shadows open up without the waxy smear that conventional noise reduction leaves behind.

Optical module corrections arrive per body-and-lens pair: distortion straightened, vignetting lifted, chromatic aberration trimmed at the edges, all matched to the exact hardware that captured the shot.

Lens sharpness profiles restore micro-contrast lost to diffraction and soft glass, pulling crisp texture back into foliage, fabric, and skin without halos.

Batch RAW conversion turns a folder or card into a queue, applying one look across hundreds of frames and writing outputs to a naming template you control.

Linear DNG output embeds every correction into a file that opens cleanly in the editing suite of your choice, keeping the round trip short.

A GPU compute toggle lets you steer denoise work between graphics card and processor per job, handy when a driver misbehaves mid-batch.

Sidecar and metadata preservation carries EXIF, IPTC, and rating fields forward by default, so nothing gets lost between camera and catalog.

A watched folder keeps an eye on a drop location and sweeps new arrivals into the pipeline on its own, letting the shoot flow while you keep shooting.

Preview scrubbing compares before and after states frame by frame, so you can judge the denoise model against real detail before committing a whole card.

## How it works

DxO PureRAW turns a folder of untouched camera RAW files into clean, corrected, editor-ready images through a single guided pass. Think of it as a darkroom assembly line: frames go in, a chain of precision stages works on each one, and polished output emerges at the other end.

**The pipeline, stage by stage:**

1. **Ingest and inspect.** You point PureRAW at a folder, a memory card, or a hand-picked selection. Each file is read, its camera body and lens are identified from the embedded metadata, and a matching optical module is pulled from the module library.
2. **Demosaic.** The Bayer or X-Trans color grid is reconstructed into full RGB data, recovering the color detail hiding between individual sensor pixels.
3. **deepPRIME neural denoising.** The frame passes through the deepPRIME network, which separates genuine texture from luminance and chroma noise. Grain melts away while fine detail, fabric weave, and feather edges stay intact.
4. **Optical module corrections.** Lens-specific profiles quietly straighten distortion, cancel vignetting, and pull apart chromatic fringing, all matched to the exact body-and-lens pairing.
5. **Lens sharpness restoration.** A per-lens model rebuilds the micro-contrast that diffraction and lens softness steal, giving edges their crispness back without halo artifacts.
6. **Output and handoff.** The corrected result is written as a linear DNG, a 16-bit TIFF, or a JPEG, with EXIF and IPTC metadata carried across, ready to drop straight into your editor of choice.

**The visual rhythm of a batch.** Queue a shoot and a thumbnail grid becomes your control room: each frame shows a before/after preview so you can watch noise dissolve and edges sharpen in real time. A progress ribbon tracks the queue, and GPU acceleration keeps the line moving briskly on supported hardware. Set your denoise model, output format, and naming template once, and every frame in the batch inherits the same recipe.

**Where it fits in your workflow.** PureRAW is designed to run *before* your main editor, not instead of it. Process a card overnight, wake up to a folder of pristine DNGs, and begin your creative grading with a clean foundation. The batch engine handles hundreds of frames unattended, while the Lightroom handoff sends finished files directly into a catalog when you prefer a tighter loop.

**Dialing in the look.** Standard deepPRIME suits high-volume passes, while deepPRIME XD brings a larger network to bear on keeper frames where every last detail matters. Toggle GPU compute per job, save presets for recurring shoots, and let the naming tokens keep your output folders tidy and predictable.

## Workflow

The workflow moves in one direction: ingest, refine, export, hand off. Every step is visible in the interface, and every step can be scripted from the CLI.

**1. Ingest — bring the RAW files in.**
Drop a folder, point at a card, or add files from a watched directory. DxO PureRAW reads the camera RAW formats directly and builds a queue. The queue shows thumbnails, body and lens identification, and an estimated processing time per frame. Files are never altered in place; the queue is a read-only staging area.

**2. Match — identify the glass.**
For each frame, the tool looks up the body-lens pair against the module database. A matched pair lights up the optical correction slot in the preview panel; an unmatched pair shows a neutral badge so you know distortion and vignetting corrections will not apply. The module name appears in the file info strip before export, so there is no ambiguity about what was applied.

**3. Choose the denoise path.**
Pick standard DeepPRIME for bulk passes and quick turnarounds, or DeepPRIME XD for high-ISO keepers where fine texture matters. The preview pane renders a crop at 100 percent so you can compare both models side by side on the actual frame, not a sample. Toggle GPU compute per job from the preview toolbar if the card is unstable or unavailable.

**4. Set the output recipe.**
Choose DNG, TIFF 16-bit, or JPEG, pick a destination folder, and apply a naming template with `{originalname}`, `{date}`, `{preset}`, and `{counter}` tokens. Metadata copy is on by default; switch it off for privacy scrubbing before delivery. Presets bundle denoise model, output format, naming, and metadata rules into a single named recipe you can recall later.

**5. Run the batch.**
Press the start control and watch the queue advance. Each frame flows through demosaic, denoise, optical correction, and sharpness restoration, then lands in the output folder with a counter suffix if a file already exists. Cancel mid-batch and completed frames stay in place; the queue remembers where it stopped. A progress readout shows frames per minute and remaining time, and the log pane surfaces GPU allocation or module lookup issues as they happen.

**6. Review before handoff.**
Use the before/after toggle to sweep through finished outputs. The preview shows the corrected render next to the original RAW at the same crop, so noise reduction and sharpness restoration are judged on real detail. Flag any frame that needs a different model and requeue it with a single click.

**7. Hand off to the editor.**
Send the finished DNGs straight into a Lightroom catalog through the bundled plugin, or simply point your editor at the output folder. Linear DNG opens in Lightroom, Capture One, and other RAW editors without a round trip, carrying the corrections baked in. The originals remain untouched, so any frame can be reprocessed with a different recipe at any time.

**Scripted runs.**
The same pipeline is available from the command line for shared stations and scheduled jobs: set input and output paths, choose the format and denoise model, force the compute backend, apply a saved preset, and set log verbosity for the invocation. Exit codes report full success, partial skips, GPU fallback, disk problems, and activation failures so batch scripts can branch on the result.

## FAQ

### Does PureRAW touch my original RAW files?

Never. Every frame you drop in is read once and left untouched on disk — all denoising, lens sharpness, and optical module work lands in a brand-new DNG, TIFF, or JPEG in your chosen output folder. Your originals stay pristine, which means you can revisit the same capture with a different denoise model whenever the mood (or the client) calls for it.

### Can I run the command-line tool on a headless workstation with nobody signed in?

The CLI leans on your interactive user profile for presets, output templates, and license state, so it expects a logged-in session to breathe. Under a bare service account it will sputter at activation. The clean route: a scheduled task set to run as a logged-in user, pointed at your watch folder, quietly churning DNGs overnight.

### Why does DeepPRIME XD crawl compared to standard DeepPRIME on my laptop?

XD runs a noticeably larger network — expect two to four times the per-frame cost — and it may quietly hand off to CPU when your GPU has modest VRAM. A practical rhythm: standard DeepPRIME for the bulk contact-sheet pass, then XD for the keeper frames you'll actually print. Toggle GPU compute per selection if a driver wobbles mid-batch.

### My lens corrections vanished from the output. What happened?

Almost always a missing optical module for that exact body-and-lens pairing, or a stale module database. Open the Modules panel, confirm both body and lens appear, and refresh the database from the Help menu. If the module name shows in the file info panel before export, the corrections will bake in.

### Can I batch a whole card while I keep editing in Lightroom?

Yes — that's the whole point of the handoff. Queue the folder, let PureRAW write linear DNGs to a fixed output directory, and the bundled plugin pulls them straight into your catalog. Pin that output folder to a fast local SSD rather than the temp default; a full card's worth of intermediates needs elbow room.

### Does the tool work on a cloned or imaged editing station?

Cloned drives can strip the license token binding on first launch. Sign out inside the app and back in, deactivate the old seat from your account if you've hit the cap, and clear the roaming settings folder on the clone only. Complete activation before you re-image the rest of the fleet, and every station starts clean.

### How do I keep noise reduction from smearing fine detail?

Think of denoise strength as a dial, not a switch. For high-ISO frames, let XD carry the load but preview at 100 percent before committing the batch. For well-exposed daylight shots, standard DeepPRIME preserves micro-texture better. And remember lens sharpness restores the micro-contrast that diffraction steals — pair it with a lighter denoise pass and details stay crisp.

## License

DxO PureRAW is released under the MIT License, which means the denoising pipeline, optical module loader, and batch conversion engine are all available for inspection, adaptation, and redistribution. You can read every line of the DeepPRIME integration, trace how lens sharpness profiles are applied, and fold the tool into your own RAW workflow without seeking special permission.

In practice, the license gives you room to move. Fork the batch scheduler to fit a studio's naming conventions, wrap the CLI in a scheduling script for overnight queue runs, or extend the DNG writer to embed custom metadata fields. Build a modified variant for a shared editing station, bundle it into a custom capture-to-delivery pipeline, or ship a tuned build to a team of retouchers — as long as the original copyright notice travels with the code.

The license asks little in return: keep the notice intact, and understand that the software is provided as-is, without warranty of any kind. The authors are not liable for lost frames, corrupted DNGs, or a batch that stalls at 3 a.m. before a client deadline.

Attribution is welcome but never required beyond the notice itself. If you build something useful on top of the denoise model or the optical correction path, share it back — better modules and sharper edge handling make every workflow stronger.