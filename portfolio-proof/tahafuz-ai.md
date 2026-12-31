# Tahafuz AI — Scam Investigation Platform

**Personal cybersecurity project | AI-assisted online safety**

[← Portfolio profile](../README.md) · [Public LinkedIn project](https://www.linkedin.com/in/mumair-cyber-expert/) · [Personal portfolio](https://muhammad-umair-3d-portfolio.pro-bo-9779.chatgpt.site/)

## Overview

Online scams often arrive through ordinary messages, fake internship offers, suspicious payment links, QR codes and screenshots. These formats can be difficult to assess without checking multiple sources. I designed Tahafuz AI as a single investigation console that organizes evidence and explains warning signs in accessible language. Its purpose is to help users make safer decisions, not to guarantee that any message or website is safe.

## My contribution

I designed the concept, investigation workflow and user-facing experience. My work combines cybersecurity knowledge with web development and applied AI to create a practical tool for everyday online safety. I focused on separating the available evidence from the risk assessment, keeping reports understandable, and supporting different types of inputs.

## Main features

| Area | What it does |
| --- | --- |
| Message analysis | Reviews suspicious text and highlights indicators such as urgency, impersonation or unusual requests. |
| URL investigation | Examines available information about potentially suspicious links and presents relevant risk signals. |
| QR-code review | Decodes QR content and routes link-like results into the investigation workflow. |
| Image and screenshot review | Extracts readable text with OCR before analysis. |
| AI-assisted assessment | Organizes warning signs and generates a risk-oriented explanation. |
| Reports and history | Presents findings, risk indicators and next steps in a structured interface and supports reviewing saved cases. |

## Technology and workflow

**Frontend:** HTML, CSS, JavaScript, responsive dashboard.  
**Application layer:** Node.js, Express and local data storage (SQLite).  
**Evidence extraction:** Tesseract.js OCR and jsQR / QR decoding.  
**Analysis:** AI-assisted interpretation of extracted content and available indicators.

`Submit → Extract → Analyze → Review evidence → Read recommendations`

The workflow separates the information a user supplies from the report they receive. External reputation or AI services depend on available provider data and cannot establish certainty.

## Security considerations

- Treat passwords, personal messages and account details as sensitive.
- Review suspicious links using appropriate controlled tools; do not assume that a URL is harmless.
- Keep service credentials on the server, outside public repositories.
- Treat AI risk scores as decision support, not calibrated probabilities.
- Review ambiguous findings and verify critical decisions independently.

## Availability and evidence

Tahafuz AI is a functional prototype. My public LinkedIn project describes the four main input types, OCR, QR analysis, scoring and reports. The complete source and private data are not public. A production deployment, independently measured accuracy and formal certification of the tool are not claimed. Contact me if you would like a demonstration or to discuss collaboration.

[View public project information](https://www.linkedin.com/in/mumair-cyber-expert/) · [Contact](mailto:mumaircyber@gmail.com)
