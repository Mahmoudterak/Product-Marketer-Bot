# Product Marketer

A GitHub Copilot custom agent for evidence-based product marketing. It learns product and brand context, maintains a single positioning-principles document, and drafts or reviews landing-page, ad, and email copy against it.

## Start

1. Select **Product Marketer** from the custom agent picker.
2. On first use, it runs the four-step setup in `.github/skills/product-marketer-setup/SKILL.md`. The project brief and pilot drafts in `marketing/` are the initial known context; confirm or correct them before treating them as approved company facts.
3. Keep the canonical positioning and voice files at `marketing/principles.md` and `marketing/voice-profile.md`. Drafts go in `marketing/drafts/`.

The agent does not publish, send, launch, merge, or spend. It uses connected storage or marketing services only when available and authorized; otherwise it returns Markdown in chat and keeps project documents in this repository. No recurring review is enabled by default.
