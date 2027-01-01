# RaahBin AI | Road Damage Dataset Studio

<div align="center">
  <a href="https://umair-raahbin-ai-showcase.pro-bo-9779.chatgpt.site/"><img src="https://umair-raahbin-ai-showcase.pro-bo-9779.chatgpt.site/assets/02-photo-library.webp" width="100%" alt="RaahBin Desktop 1.1 — actual local photo library with practice images"></a>
</div>

<p align="center"><strong>Muhammad Umair · UM Technology · Applied AI and computer vision</strong></p>

<p align="center"><strong><a href="https://umair-raahbin-ai-showcase.pro-bo-9779.chatgpt.site/">Open live project showcase</a></strong> · <a href="#documented-tests-and-limitations">Verification and limitations</a> · <a href="../README.md">Back to portfolio</a></p>

## Project overview

RaahBin AI is a desktop research and road-damage dataset studio for two target classes: **crack** and **pothole**. It organizes road image collections and selected video frames, proposes labels with local CPU inference, gives the reviewer a structured approval and correction workflow, and prepares YOLO-ready training exports from reviewed real data.

| Project area | Details |
| --- | --- |
| Application release | RaahBin Desktop 1.1, dated 1 January 2027 |
| Computer vision | Local YOLO model families, ONNX Runtime, preprocessing, bounding-box suggestions and quality checks |
| Dataset pipeline | RDD2022 source catalogue, import, Best Frames, local photo library, review queue, manual approval and 80/10/10 export |
| Storage | SQLite-backed local project; optional Google Drive workflow |
| Delivery | Windows x64 installer supplied; native installation and live Google sign-in remain unverified |

## Actual interface walkthrough

These are screenshots captured from the supplied v1.1 UI running with its corresponding source backend in a disposable Linux practice workspace. They are not extracted video stills or concept mockups. The live gallery contains **all 16 uncropped 4K captures** in workflow order.

| Photo library | AI marking controls |
| :---: | :---: |
| [<img src="https://umair-raahbin-ai-showcase.pro-bo-9779.chatgpt.site/assets/02-photo-library.webp" width="400" alt="Actual v1.1 photo library showing eight practice images">](https://umair-raahbin-ai-showcase.pro-bo-9779.chatgpt.site/#view-6) | [<img src="https://umair-raahbin-ai-showcase.pro-bo-9779.chatgpt.site/assets/07-mark.webp" width="400" alt="Actual AI marking settings and queue">](https://umair-raahbin-ai-showcase.pro-bo-9779.chatgpt.site/#view-7) |
| **Structured photo library** | **Local marking and cross-check** |
| [<img src="https://umair-raahbin-ai-showcase.pro-bo-9779.chatgpt.site/assets/13-pothole-candidate-editor.webp" width="400" alt="Actual pothole candidate editor with a suggested bounding box">](https://umair-raahbin-ai-showcase.pro-bo-9779.chatgpt.site/#view-11) | [<img src="https://umair-raahbin-ai-showcase.pro-bo-9779.chatgpt.site/assets/09-exports.webp" width="400" alt="Actual YOLO dataset export options">](https://umair-raahbin-ai-showcase.pro-bo-9779.chatgpt.site/#view-13) |
| **Candidate label inspection** | **Training dataset export settings** |

[View all 16 full-resolution application screens and details](https://umair-raahbin-ai-showcase.pro-bo-9779.chatgpt.site/#gallery).

## Workflow

1. Create or open a disposable local project; optionally configure Google Drive where required.
2. Import authorized road photographs from local files and selected frames, or use the RDD2022 country collections.
3. Run local computer-vision models to mark candidate crack and pothole boxes.
4. Review uncertain or conflicting suggestions in the quality desk and annotation editor. Correct or confirm the labels as appropriate.
5. Keep approved decisions separate from flagged examples, avoiding duplicates and retaining the source context.
6. Export reviewed real data and YOLO labels. The supported split is 80% training / 10% validation / 10% test; keep correlated frames from the same route together to avoid leakage.

## Technologies

| Component | Purpose |
| --- | --- |
| Python 3.12, Flask, Waitress | Local backend, UI routing and dataset-processing services |
| YOLO, ONNX Runtime, NumPy, Pillow | Local computer-vision inference and image preparation |
| RDD2022 and YOLO-format exports | Dataset collection and training preparation |
| SQLite | Local catalogue, metadata and review state |
| HTML5, CSS3, JavaScript, Canvas | Interactive desktop UI, annotation, zoom and pan |
| C host, Microsoft WebView2, Windows x64, NSIS | Packaged desktop host and installer |
| Google Drive, Windows EFS and DPAPI | Optional storage workflow and designed Windows credential/storage protections |

## Documented tests and limitations

- The supplied release test report records **343 automated tests passed** (not a freshly rerun complete test suite).
- The fresh local source-run walkthrough opened all nine workspace views and produced 16 actual 4K screenshots.
- The eight-image bundled practice scan completed with one manually confirmed practice decision and seven flagged images. The result is a workflow check, not model accuracy or evidence of a production-trained dataset.
- The supplied source and installer ZIP files passed CRC integrity checks. The installer SHA-256 matched the supplied release report.
- Native Windows installation, WebView2 activation, EFS, DPAPI, live Google OAuth and multi-PC synchronization remain unverified. The Windows installer is unsigned. No accuracy percentage, production cloud deployment or real-world road-damage outcome is claimed.
- Practice images are excluded from actual training exports. Training and evaluation require representative, independent data and careful human-reviewed labels.

## Gallery and privacy

The [public RaahBin AI project showcase](https://umair-raahbin-ai-showcase.pro-bo-9779.chatgpt.site/) displays the original interface captures and engineering details. It is a portfolio presentation, not an online inference service. The private source, Windows installer, original road collection, model weights, credentials and production databases are not published here.

---

[Return to Muhammad Umair's profile and Projects](../README.md)
