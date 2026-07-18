# LiftPDF — Private Browser-Based Document Platform

[Live product](https://liftpdf-rosy.vercel.app/) · [Public repository](https://github.com/nonofury75/liftpdf) · [Back to portfolio](../README.md)

## Executive summary

LiftPDF is a production web product offering 17 PDF workflows through a consistent browser interface. Supported operations process documents locally, reducing unnecessary uploads and creating a fast privacy-oriented experience without accounts or desktop installation.

## Product scope

### Conversion

JPG to PDF, PNG to PDF, Images to PDF, PDF to JPG, PDF to PNG, and PDF to Text.

### Organization

Merge PDF, Split PDF, Delete Pages, Extract Pages, Reorder Pages, and Rotate PDF.

### Editing and security

Compress PDF, Add Page Numbers, Watermark PDF, Protect PDF, and Unlock PDF.

## Product architecture

| Concern | Implementation |
| --- | --- |
| Application | Next.js 15, React 19, TypeScript |
| Document processing | pdf-lib, PDF.js, qpdf-wasm |
| Packaging | JSZip |
| Interface | Tailwind CSS, Radix Slot, Lucide |
| Testing | Playwright end-to-end tests |
| Quality | TypeScript, ESLint, Prettier, production builds |
| Deployment | Vercel |

## Privacy model

For supported tools, files remain within the browser workflow:

1. Select documents from the device.
2. Process them locally.
3. Preview or configure the result.
4. Download the finished file.

Analytics require consent and are separated from document data.

## Beyond the core tools

LiftPDF also includes:

- shared interaction patterns across tools;
- structured product and release documentation;
- an educational learning centre;
- technical SEO page clusters;
- consent-aware analytics;
- privacy, security, and trust content;
- responsive design and accessibility review.

## What this project demonstrates

- Shipping and maintaining a public product
- Browser-side processing of complex files
- Reusable product architecture across many tools
- Privacy-aware UX and honest security claims
- Automated browser testing
- Product-led SEO and content architecture
- Feature-depth upgrades after initial launch
