# Scientific Figure Builder

Create editable scientific figures in PowerPoint with Codex. This repository now ships one standalone skill. The previous three-skill plugin and marketplace installation have been retired.

## Install

Clone the repository and copy the [scientific-figure-builder](scientific-figure-builder/) folder into your Codex skills directory (normally `~/.codex/skills/`). The installed file should be `~/.codex/skills/scientific-figure-builder/SKILL.md`. If migrating, disable the old plugin to avoid duplicate skill names. Start a new Codex session.

PowerPoint construction uses Node.js, the Codex Presentations skill and its `@oai/artifact-tool` environment. The image processing helpers use Python 3.10+ and Pillow. A generative image backend is only needed for image generation or generative enhancement.

## Try it

> Use $scientific-figure-builder to draw an editable encoder-decoder architecture in PowerPoint. Show three encoder stages, a bottleneck, three decoder stages and a skip connection between each matching pair. Label the input and output.

- **Specified diagram** - Build native shapes, text, equations and connectors directly from the brief.
- **Accepted reference** - Reconstruct editable components and preserve complex imagery as traceable crops.
- **Visual exploration** - Generate a complete draft with a selected backend and confirm the result before segmentation.

The skill checks individual blocks and the complete rendered figure. Keep measured plots and scientific evidence intact. Complex raster illustrations remain images.

See the [workflow](scientific-figure-builder/SKILL.md) and [MIT license](LICENSE).
