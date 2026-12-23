# Candle

*Sacred tools for the examined life.*

Candle is a collection of experimental web experiences for reflection, dialogue, and AI-mediated inquiry. Its design brings together contemplative traditions, symbolic exploration, and questions about human agency.

## Explore the source

| Experience | Source |
| :--- | :--- |
| **The Temple** — the collection's entry point | [index.html](index.html) |
| **The Courtyard** — a conversational space | [app.html](app.html) |
| **The Candle** — a visual and contemplative experience | [candle.html](candle.html) |
| **Sacred Geometry** | [geometry.html](geometry.html) |
| **The I Ching** — the Book of Changes | [iching.html](iching.html) |
| **The Oracle** | [lit.html](lit.html) |
| **Natal Chart** | [natal.html](natal.html) |
| **Sara** — a dialogue interface | [sara/index.html](sara/index.html) |
| **The Trace** — an experimental approach to AI-mediated process evidence | [trace/index.html](trace/index.html) · [evaluator](trace/evaluate.html) |

## The research connection

The Trace explores ideas from Vicente Hinojosa's **Process-Centered Accountability (PCA)** research, distinguishing intention, action, and outcome. Its scoring interface is an experimental instrument, not an independently validated measure of a person's agency, consciousness, authorship, or ethical worth.

The [research portfolio](https://vicentehinojosa.github.io/) provides the framework, four public working papers, and current directions for collaboration.

## Technical overview

The repository contains static HTML interfaces and JavaScript server-side handlers in [api/](api/). The [Vercel configuration](vercel.json) includes clean URLs and API routing. The server-side code includes integrations with Anthropic, Stripe, and Upstash; credentials and deployment configuration belong in the hosting environment, never in the repository.

This README describes the source tree as it exists, not a verified live deployment or supported product release. The payment and model integrations require separate end-to-end review before use. For development, use synthetic examples, test-mode payment credentials where applicable, and avoid submitting personal or confidential conversation data to the experimental interfaces.

## Author

[Vicente Hinojosa](https://vicentehinojosa.github.io/) · Artist, writer, independent researcher.

