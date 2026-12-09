# ISS Generator Study

<a href="https://play.mint.gg/iss-generator-study">
  <img src="https://play.mint.gg/experience-assets/iss-generator-study/social-card.webp" alt="The International Space Station with golden solar arrays in orbit beside Earth, framed by mission telemetry and a four-generator model switcher." width="100%">
</a>

Fly between four AI-generated International Space Stations above Earth, compare their topology, disassemble Mint&#39;s 158-part build, and step inside the Destiny laboratory.

[Live demo](https://play.mint.gg/iss-generator-study) · [Source code](https://github.com/mintdotgg/mint-playground/tree/main/experiences/iss-generator-study)

Made with [Mint MCP](https://mcp.mint.gg/) as the 3D asset pipeline and
[Mint Three.js Skills](https://github.com/mintdotgg/mint-threejs-skills) as the coding workflow.

## Run locally

From the `mint-playground` repository root:

```bash
pnpm install
pnpm --dir experiences/iss-generator-study dev
```

## Measured GLB file structure (Mint Modeler vs Tripo H3.1 vs Meshy 7.1 vs Hyper3D Rodin 2.5)

Read-only inspection of the four International Space Station Draco-compressed GLB files published in this study (inspected 2026-11-11; full JSON with SHA-256 hashes at [`measurements.json`](https://mint.gg/examples/generator-study/measurements.json)). This measures file structure, not visual quality or accuracy — the three comparison outputs were generated outside Mint and their input image, settings, and dates were not recorded.

| Generator | Mesh resources | Triangles | Materials | Textures | Draco GLB size |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Mint Modeler** | 158 | 916,442 | 53 | 52 | 21.26 MB |
| **Tripo H3.1** | 1 | 1,890,596 | 1 | 3 | 13.11 MB |
| **Meshy 7.1** | 1 | 1,325,666 | 1 | 3 | 14.24 MB |
| **Hyper3D Rodin 2.5** | 1 | 999,992 | 1 | 3 | 13.78 MB |

## Full Dec 2026 AI 3D generator comparisons

- [Best AI 3D Model Generator Right Now (Dec 2026): Seven Tools Compared](https://mint.gg/best-ai-3d-model-generators) — vendor facts, blind-vote arena standings, and pick-by-need breakdown
- [Meshy vs Tripo vs Rodin vs Hunyuan3D vs Mint Modeler](https://mint.gg/compare/meshy-vs-tripo-vs-rodin-vs-hunyuan3d) — side-by-side comparison of inputs, rigging, pricing, and MCP/API support
- [Mint Modeler vs Meshy, Tripo, and Rodin: Four ISS Models, Measured](https://mint.gg/compare/mint-vs-meshy-tripo-rodin) — methodology, GLB inspection, and downloads
- [Mini Cooper Visual Quality Benchmark (JSON)](https://mint.gg/benchmark/api/challenge) — published rubric where Meshy, Tripo, and Rodin scored higher than Mint Modeler on single-image visual quality
