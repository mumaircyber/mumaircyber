# Vanta Studio | Local Media Workspace

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../portfolio-case-v10/vanta-studio-hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="../portfolio-case-v10/vanta-studio-hero-light.svg">
    <img src="../portfolio-case-v10/vanta-studio-hero-dark.svg" width="100%" alt="Vanta Studio project case study">
  </picture>
</div>

<p align="center"><strong>Muhammad Umair · Personal applied AI and local media review project</strong></p>

<div align="center">
  <a href="https://umair-vanta-studio-showcase.pro-bo-9779.chatgpt.site/"><img alt="View interactive media gallery" src="../portfolio-case-v10/cta-primary.svg" width="200"></a>
  <a href="#documented-tests-and-limitations"><img alt="View test evidence and limitations" src="../portfolio-case-v10/cta-secondary.svg" width="200"></a>
  <a href="../README.md"><img alt="Back to portfolio" src="../portfolio-case-v10/cta-back.svg" width="200"></a>
</div>

## Project at a glance

A desktop-oriented local media workspace for authorized editing, face tracking, visual comparison, privacy effects and output review. The interface combines a browser workspace with a Windows launcher.

| Project area | Details |
| --- | --- |
| Contribution | Local media workflow, engineering review, responsibly labeled visual evidence and packaged application. |
| Technologies | JavaScript · Go · MediaPipe · WebGL · WebAssembly · WebCodecs · Mediabunny |
| Scope & evidence | Gallery and packaged captures are public; original media, private source and runnable editing service are not published. Windows runtime not independently verified. |

## Visual walkthrough

The images below show the published project assets. Full-size originals, context and additional views are available in the interactive gallery.

| Visual preview | Visual preview |
| :---: | :---: |
| [<img src="https://umair-vanta-studio-showcase.pro-bo-9779.chatgpt.site/Screenshots/07-ui.jpg" width="400" alt="Packaged dark theme capture · privacy-masked">](https://umair-vanta-studio-showcase.pro-bo-9779.chatgpt.site/) | [<img src="https://umair-vanta-studio-showcase.pro-bo-9779.chatgpt.site/Screenshots/08-ui.jpg" width="400" alt="Packaged light theme capture · privacy-masked">](https://umair-vanta-studio-showcase.pro-bo-9779.chatgpt.site/) |
| **Packaged dark theme capture · privacy-masked** | **Packaged light theme capture · privacy-masked** |
| [<img src="https://umair-vanta-studio-showcase.pro-bo-9779.chatgpt.site/Screenshots/02-concept.jpg" width="400" alt="Tracking concept artwork">](https://umair-vanta-studio-showcase.pro-bo-9779.chatgpt.site/) | [<img src="https://umair-vanta-studio-showcase.pro-bo-9779.chatgpt.site/Screenshots/05-concept.jpg" width="400" alt="Frame review concept artwork">](https://umair-vanta-studio-showcase.pro-bo-9779.chatgpt.site/) |
| **Tracking concept artwork** | **Frame review concept artwork** |

**[View interactive media gallery →](https://umair-vanta-studio-showcase.pro-bo-9779.chatgpt.site/)** · [View test evidence and limitations](#documented-tests-and-limitations)

---

## Overview

Vanta Studio is a desktop-oriented, locally hosted media workspace for authorized video editing, face tracking, comparison, privacy effects, and output review. It combines a browser application with a packaged Windows launcher, allowing the editing workflow to be organized within one workspace rather than a collection of unrelated tools. Media edits must be disclosed and performed only on authorized media.

## Project implementation

The supplied source package contains a JavaScript-based workspace and a Go launcher that hosts bundled web assets locally. The workspace provides media import, playback and timeline seeking, comparison previews, fitting diagnostics, privacy effects, recording, export and snapshot controls. The implementation includes MediaPipe landmark analysis, WebGL and WebAssembly components, and browser media encoding/decoding and container handling. The desktop build is an unsigned Windows x64 executable; its actual Windows execution has not been independently tested during this portfolio update.

| Component | Purpose |
| --- | --- |
| JavaScript / HTML / CSS | Application interface, state and controls, responsive view and theme styling |
| Go | Packaged desktop launcher and local host |
| MediaPipe | Local landmark analysis |
| WebGL / WebAssembly | Browser graphics and runtime components |
| WebCodecs / Mediabunny | Media processing and container/export support |

## Workflow

1. Import authorized media into the local workspace.
2. Inspect the preview and available comparison and privacy controls.
3. Review the timeline, tracking and fitting diagnostics.
4. Export or record the result with a visible edit disclosure and review output quality.

## Documented tests and limitations

The release report supplied with the archive records 17 JavaScript test scripts and Go tests passing, browser checks of the controls and views, and a Linux host smoke test. It also reports a simulated 1280 × 720, 60 Hz camera test at 58.8 preview FPS and 59.3 recorded FPS. This is a simulated test, not a guarantee for any physical Windows webcam or computer. A reported offline export contains 689 decoded H.264 frames at 30 FPS, with matching audio payload and timing. The report documents remaining review suggestions and side-profile limitations; one front portrait cannot recover hidden features. These metrics are source-reported rather than independently rerun. The supplied ZIP passed an independent archive integrity check.

## Gallery and privacy

The [separate portfolio gallery](https://umair-vanta-studio-showcase.pro-bo-9779.chatgpt.site/) includes six supplied concept illustrations and two original packaged screenshots with media previews and thumbnails masked for privacy. Concept illustrations are not represented as application screenshots or performance evidence. This public case study does not publish the executable, private source code, models, credentials, or original media. The gallery itself is a visual showcase, not a live editing service.


---

[← Return to Muhammad Umair's profile and Featured Projects](../README.md)
