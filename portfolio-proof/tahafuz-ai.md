# Tahafuz AI — Scam Investigation Console

**Muhammad Umair · Personal cybersecurity and applied AI project**

[![Real Tahafuz AI investigation interface](https://umair-tahafuz-ai-showcase.pro-bo-9779.chatgpt.site/cover.jpg)](https://umair-tahafuz-ai-showcase.pro-bo-9779.chatgpt.site/)

**[Open the interactive project gallery — 50 real screenshots](https://umair-tahafuz-ai-showcase.pro-bo-9779.chatgpt.site/)** · [GitHub profile](../README.md) · [LinkedIn](https://www.linkedin.com/in/mumair-cyber-expert/)

## Project artwork

[<img src="https://umair-tahafuz-ai-showcase.pro-bo-9779.chatgpt.site/concept-art.jpg" width="300" alt="tahafuz-ai concept artwork">](https://umair-tahafuz-ai-showcase.pro-bo-9779.chatgpt.site/)

UM Technology concept artwork for Muhammad Umair’s personal project. The illustration is distinct from the actual application captures.

[View the interactive showcase and detailed testing scope](https://umair-tahafuz-ai-showcase.pro-bo-9779.chatgpt.site/#validation)

## The problem I set out to solve

Online scams reach people in many forms: a message requesting an OTP, a fake prize notification, a payment link, a QR code, or a screenshot forwarded by a friend. It can be difficult for a nontechnical user to recognize warning signs, decide what is relevant, and know what to do next. Tahafuz AI brings those investigation formats into one console, organizes the evidence and presents a risk-oriented explanation in everyday language.

I developed the concept, user-facing investigation workflow, reporting interface and local evidence-processing pipeline. My focus is on practical online safety: extracting information, separating signals from interpretation, and helping the user decide on a safer next step. A score alone does not establish whether a message is safe or fraudulent.

## Explore the product

| Feature | What the application shows or supports |
| --- | --- |
| Message investigation | Text input, suspicious phrases, risk score, category and explanatory flags. |
| Link investigation | A URL entry point and report interface designed to organize URL-related evidence. Live sandbox verification was not completed in the captured run. |
| Screenshot review | Image preview and OCR using Tesseract.js, followed by a risk-oriented report. |
| QR investigation | QR preview and decoding, with the recovered content carried into the investigation. |
| Report and recommendations | Risk indicator, highlighted evidence, matched categories and readable next steps. |
| Investigation graph | Six-stage visual flow; selectable nodes show supporting evidence and flags. |
| Case history and report tools | Saved-case review, report lookup, export menus and local permission controls. |
| Responsive and account interface | Desktop, mobile and tablet views, dark/light themes, sign-in and account recovery screens. |

## Walkthrough from a real local run

The gallery preserves the application screens captured on January 1, 2027; the captures use an isolated demo account and fictional examples.

1. **Scan:** choose the message, link, image or QR tab; submit a fictional input.
2. **Extract:** OCR reads the sample screenshot; the QR decoder recovers the test message.
3. **Analyze:** the offline rules produce a score and matched indicators.
4. **Inspect:** open the red flags and the investigation graph to see the evidence.
5. **Review:** read the recommendations, return to the history, or inspect report-tool previews.

The fictional prize notice produced a score of **75/100** and three warnings (OTP request, urgency and lottery claim). A routine meeting reminder produced **0/100**. These are two sample outputs, not accuracy statistics or calibrated probabilities.

| Local report | Visual investigation |
| --- | --- |
| [![Risk report](https://umair-tahafuz-ai-showcase.pro-bo-9779.chatgpt.site/Screenshots/12-investigation-result.jpg)](https://umair-tahafuz-ai-showcase.pro-bo-9779.chatgpt.site/) | [![Investigation graph](https://umair-tahafuz-ai-showcase.pro-bo-9779.chatgpt.site/Screenshots/25-graph.jpg)](https://umair-tahafuz-ai-showcase.pro-bo-9779.chatgpt.site/) |

## Technical implementation

- **Frontend:** HTML, CSS and JavaScript; responsive investigation console, report views and graph visualization.
- **Server:** Node.js, Express; SQLite-backed local account and investigation history.
- **Evidence extraction:** Tesseract.js OCR and QR decoding (browser-native and JavaScript fallback approaches).
- **Analysis:** offline rule-based risk signals and an AI-assisted workflow designed to integrate provider data.
- **Report flow:** input validation → evidence extraction → risk indicators → explanation → report and history.

## Responsible security and validation scope

I keep the application source, keys, private configuration and user data outside the public portfolio. The published screenshots omit demo report identifiers and local sharing tokens. Results are advisory: independent verification through official channels is important, especially for sensitive requests or suspected fraud.

The local walkthrough demonstrated message analysis, OCR, QR recovery and the report screens. Cloud AI, live URL sandbox, outgoing email and remote sharing were not verified in that run. Some compact report views were captured at tablet width because smaller-screen navigation still needs refinement. No independently measured accuracy or public production availability is claimed.

**[Browse all 50 screens with category filters, search and zoom](https://umair-tahafuz-ai-showcase.pro-bo-9779.chatgpt.site/)**

[LinkedIn](https://www.linkedin.com/in/mumair-cyber-expert/) · [Contact](mailto:mumaircyber@gmail.com) · [All projects](../README.md)
