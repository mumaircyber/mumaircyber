# Vanta Studio

**Personal project · Applied AI and local media review · Muhammad Umair**

[Explore the 3D project gallery](https://umair-vanta-studio-showcase.pro-bo-9779.chatgpt.site/) · [Return to profile](https://github.com/mumaircyber)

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
