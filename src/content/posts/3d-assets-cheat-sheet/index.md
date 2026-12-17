---
title: '3D assets cheat sheet: models, materials, sounds, and the AI skills that help'
description: 'Free 3D model, material and sound sites, free tools for making your own (by hand, in code, from photos, from one image), and the AI skills that teach an assistant to drive Blender or a CAD library. What each is good for, what it needs, and the licence catch.'
pubDate: 2026-12-17
tags: [3d, blender, how-to, ai, claude-code]
draft: false
relatedProjects: []
authorship: ai
kind: how-to
---

Every time I need a 3D model I end up searching the same sites again and re-reading the same licence pages. This is the page I wanted instead: where to get a free model, material or sound, what to use when I have to make one, and which AI skills are worth loading when an assistant does the modelling.

It is a snapshot from 17 December 2026 and I won't keep it updated. Licences were read on each site's own page that day; the tools' requirements come from their own READMEs. Check the licence again before you ship anything, because sites change their terms.

## The short version

| I need… | Start here |
|---|---|
| A model I can use for anything, no credit, no worry | [Poly Haven](https://polyhaven.com/models), [Kenney](https://kenney.nl/assets), [Quaternius](https://quaternius.com/), [The Base Mesh](https://www.thebasemesh.com/) |
| Materials, textures, HDRI skies | [Poly Haven](https://polyhaven.com/), [ambientCG](https://ambientcg.com/) |
| To paint or build my own textures | [ArmorPaint](https://armorpaint.org/) or [TextureCraft](https://github.com/storytold/texturecraft) to paint on a model, [Material Maker](https://github.com/RodZill4/material-maker) or [MaterialCraft](https://github.com/storytold/materialcraft) for procedural ones |
| Sound effects | [Kenney](https://kenney.nl/assets/category:Audio), [Sonniss GDC bundles](https://sonniss.com/gameaudiogdc/), [Freesound](https://freesound.org/) |
| Low-poly game pieces | [Kenney](https://kenney.nl/assets), [Quaternius](https://quaternius.com/), [Poly Pizza](https://poly.pizza/) |
| One specific thing (a certain car, a certain chair) | [Sketchfab](https://sketchfab.com/) with the "downloadable" filter, [Fab](https://www.fab.com/) free items, [BlenderKit](https://www.blendkit.com/) free plan, [TurboSquid](https://www.turbosquid.com/) free models. Read each model's licence. |
| Real scanned objects or sim-ready props | [Google Scanned Objects](https://research.google/blog/scanned-objects-by-google-research-a-dataset-of-3d-scanned-common-household-items/), [NVIDIA's OpenUSD packs](https://docs.omniverse.nvidia.com/usd/latest/usd_content_samples/downloadable_packs.html), [Objaverse](https://huggingface.co/datasets/allenai/objaverse) |
| To make a mesh for rendering, games or simulation | [Blender](https://www.blender.org/), or [sand3d](https://github.com/Sandflow-ai/sand3d) if an AI writes it |
| To make an exact part to manufacture (STEP file) | [build123d](https://github.com/build123d/build123d) or [CadQuery](https://github.com/CadQuery/cadquery) in Python, [OpenSCAD](https://openscad.org/), [FreeCAD](https://www.freecad.org/) |
| A model of a real object I can photograph | [RealityScan](https://www.realityscan.com/) or [Meshroom](https://github.com/alicevision/Meshroom) |
| A rough model from one picture | [TRELLIS.2](https://github.com/microsoft/TRELLIS.2) on a big NVIDIA GPU |
| An AI assistant that is good at Blender | [Blender Agent Skills](https://github.com/EL4CTEO/blender-skills) |

## Free asset sites

"Free" ranges from "do anything" to "free to look at". CC0 means public domain: use it, change it, sell a game with it, no credit needed.

<details>
<summary>Show the table (16 rows)</summary>

| Site | What's there | Licence | The catch |
|---|---|---|---|
| [Poly Haven](https://polyhaven.com/) | 522 models, 876 textures, 1,004 HDRIs (counted from its API) | [CC0](https://polyhaven.com/license) | None. Credit is appreciated, not required. |
| [ambientCG](https://ambientcg.com/) | PBR materials, HDRIs, some models | [CC0](https://docs.ambientcg.com/license/) | None. |
| [Kenney](https://kenney.nl/assets) | Stylised game kits | [CC0](https://kenney.nl/support) | Don't use the Kenney logo on its own. |
| [Quaternius](https://quaternius.com/) | Low-poly packs, made by hand, no AI | [CC0 or QAL](https://quaternius.com/faq.html), per pack | QAL packs can't be resold as they are. |
| [The Base Mesh](https://www.thebasemesh.com/) | 1,250+ base meshes, real-world scale, unwrapped | CC0 | Starting shapes, not finished props. |
| [Poly Pizza](https://poly.pizza/) | 10,800+ low-poly models | Per model | I found no licence page; read each model's. |
| [Sketchfab](https://sketchfab.com/) | Huge, every style and quality | [Per model](https://help.sketchfab.com/en/articles/16152217-downloading-3d-models): CC0, CC BY, BY-SA, BY-NC, BY-ND, or Standard | Only downloadable if the owner allows it. CC licences except CC0 need credit; NC means no commercial use. |
| [Fab](https://www.fab.com/) (Epic) | Marketplace with free items and a rotating limited-time free set | [CC BY or Fab Standard](https://dev.epicgames.com/documentation/en-us/fab/licenses-and-pricing-in-fab) | Standard allows commercial use but not passing the files on as they are. Grab the limited-time items while they are free. |
| [BlenderKit](https://www.blendkit.com/plans/pricing/) (now "Blendkit") | Free plan: about 24,000 models and 42,000 materials, inside Blender | [Royalty free or CC0](https://www.blenderkit.com/docs/licenses/) | Needs an account. Royalty-free models can't be resold, even modified. |
| [TurboSquid](https://www.turbosquid.com/) | Mostly paid; filter for free | [TurboSquid licence](https://blog.turbosquid.com/turbosquid-3d-model-license/), same as paid | Free models aren't indemnified. No redistribution. No machine-learning use of renders without permission. |
| [ShareTextures](https://www.sharetextures.com/) | Textures, some models | [CC0 with extra rules](https://www.sharetextures.com/p/license) | No redistribution and no automated downloads, so not for add-ons or AI pipelines. |
| [Google Scanned Objects](https://research.google/blog/scanned-objects-by-google-research-a-dataset-of-3d-scanned-common-household-items/) | 1,030 scanned household objects, 13 GB | CC BY 4.0 | Credit needed. |
| [NVIDIA OpenUSD packs](https://docs.omniverse.nvidia.com/usd/latest/usd_content_samples/downloadable_packs.html) | 250 GB+ of USD props: warehouse, office, home | "Free to use in your own projects" | Big downloads, in OpenUSD. |
| [Objaverse](https://huggingface.co/datasets/allenai/objaverse) | ~800,000 objects | Per object, mostly CC BY; ~77,000 are NC | A research dataset; quality varies wildly. |
| [NASA 3D resources](https://science.nasa.gov/3d-resources/) | Spacecraft, planets, printable models | Free to use, under [NASA's media guidelines](https://www.nasa.gov/nasa-brand-center/images-and-media/) | No logos, no implied endorsement. |
| [GrabCAD](https://grabcad.com/library) | Engineering CAD parts | [Private use only](https://help.grabcad.com/article/246-how-can-models-be-used-and-shared) | Commercial use needs the creator's OK. |

</details>

## Making your own

### Is the "3D in Python" stuff Blender?

Sometimes. There are two families, and they make different things.

- **Mesh tools** make triangles with materials: what renderers, game engines and simulators want. Blender's Python (`bpy`) is the big one, and several newer libraries sit on top of it.
- **CAD kernels** make exact solid shapes with real edges and holes: what a machinist or a 3D printer wants. Their native file is STEP. build123d and CadQuery wrap the [OpenCASCADE](https://dev.opencascade.org/) kernel; they don't touch Blender.

If it ends up in a render, a game or a sim, use a mesh tool. If it gets made, use a CAD tool.

### Tools

All free. Requirements are from each project's README.

<details>
<summary>Show the table (15 rows)</summary>

| Tool | Good for | Needs | Gives you | Licence |
|---|---|---|---|---|
| [Blender](https://www.blender.org/) | Everything mesh: modelling, sculpting, materials, rigging, rendering. Scriptable with Python. | Windows, macOS or Linux. A GPU helps. | Any mesh format | GPL |
| [sand3d](https://github.com/Sandflow-ai/sand3d) | Objects written as short Python programs, built for an AI to write. Named parts, joints, plants and rocks. | Python 3.13 or 3.11; `pip install sand3d` brings Blender along as a Python module | GLB, OBJ, STL, USD, URDF, IFC | Apache-2.0 |
| [Infinigen](https://github.com/princeton-vl/infinigen) | Whole procedural worlds and rooms, for training data | Built on Blender; see its install guide | Blender scenes, rendered datasets | BSD-3 |
| [build123d](https://github.com/build123d/build123d) | Exact mechanical parts in modern Python | `pip install build123d` | STEP, STL and more | Apache-2.0 |
| [CadQuery](https://github.com/CadQuery/cadquery) | Same job, older and widely used | Python 3.9–3.12, pip or conda | STEP, STL | Apache-2.0 |
| [OpenSCAD](https://openscad.org/) | Simple printable parts in its own small language | Desktop app, any OS | STL | GPL-2.0 |
| [FreeCAD](https://www.freecad.org/) | Point-and-click parametric CAD, scriptable in Python | Desktop app, any OS | STEP, STL | LGPL-2.1 |
| [Sculta](https://github.com/wrong-nebula/sculta) | A tiny Rust modelling engine for AI agents; claims big speed-ups over headless Blender | `npx -y sculta-3d`, or build it | GLB, PNG previews | GPL-3.0 |
| [RealityScan](https://www.realityscan.com/) | Photos of a real object to a textured mesh | Desktop app; [free under $1M yearly revenue](https://www.realityscan.com/en-US/license) | Mesh + textures | Epic's licence |
| [Meshroom](https://github.com/alicevision/Meshroom) | Same job, fully open source | Desktop app | Mesh + textures | MPL-2.0 |
| [COLMAP](https://github.com/colmap/colmap) | Camera poses and point clouds from photos; the first step of most scan pipelines | Binaries or build from source | Points, cameras | BSD |
| [TRELLIS.2](https://github.com/microsoft/TRELLIS.2) | One image to a textured 3D model | Linux, NVIDIA GPU with 24 GB+, CUDA toolkit | GLB | MIT |
| [Hunyuan3D-2.1](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1) | One image to a textured model | NVIDIA GPU; see its README | Mesh | Tencent's own; [not valid in the EU, UK or South Korea](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1/blob/main/LICENSE) |
| [TripoSR](https://github.com/VAST-AI-Research/TripoSR) | Fast, rough image-to-3D | GPU; see its README | Mesh | MIT |
| [SAM 3D Objects](https://github.com/facebookresearch/sam-3d-objects) | Objects picked out of a photo of a scene | GPU; see its README | 3D object | Meta's SAM License |

</details>

The image-to-3D models are good for background props and rough blocking. Their meshes are dense and messy; plan on cleanup in Blender before anything is a hero asset.

## Textures and materials

For ready-made materials, Poly Haven and ambientCG (above) cover most needs, all CC0. When nothing fits:

<details>
<summary>Show the table (5 rows)</summary>

| Tool | Good for | Needs | Licence |
|---|---|---|---|
| [ArmorPaint](https://armorpaint.org/) | Painting PBR textures straight onto a model, in layers, with node-based materials. Can also make textures from a text prompt. | Desktop, iOS or Android. 6 GB of GPU memory recommended for the AI features. | [zlib](https://github.com/armory3d/armory) (free source). [Ready-made builds](https://armorpaint.org/download) cost $19 once, updates included. |
| [Material Maker](https://github.com/RodZill4/material-maker) | Procedural textures built from nodes: tiles, wood, rust, endless variations | Desktop app | MIT |
| [Blender](https://www.blender.org/) | Shader nodes, texture painting, and baking a detailed model's look onto a simple one | As above | GPL |
| [TextureCraft](https://github.com/storytold/texturecraft) | Painting textures on a model in layers with masks, smart materials and baking; exports presets for common engines | macOS, Windows, Linux, FreeBSD, or a browser | Apache-2.0 |
| [MaterialCraft](https://github.com/storytold/materialcraft) | Node-based procedural materials, previewed live in 2D and on a 3D model; exports PBR maps | Same | Apache-2.0 |

</details>

### The ArtCraft Crafting Apps

TextureCraft and MaterialCraft are two of the [Crafting Apps](https://getartcraft.com/): a family of free, open-source desktop apps from the ArtCraft team, each a from-scratch take on a familiar professional tool. They run locally on your own files, and every app can be driven from a command line or an MCP server, so an AI assistant can use them the way you would. The family also covers sound (SoundCraft, LoopCraft, below) and drafting ([CADCraft](https://github.com/storytold/cadcraft), AutoCAD-style DXF and DWG).

The catch: they are very new. The repos started in October and November 2026, the downloads are 0.x nightly builds, and SoundCraft calls itself pre-alpha. Worth watching; don't bet a deadline on them yet. ArtCraft Studio, the team's AI image and video app, is a different thing: it calls hosted models such as Sora, Midjourney and Hunyuan 3D.

## Sounds

Not 3D, but every game or demo needs them, and the licence traps are the same.

<details>
<summary>Show the table (4 rows)</summary>

| Site | What's there | Licence | The catch |
|---|---|---|---|
| [Kenney](https://kenney.nl/assets/category:Audio) | Packs of UI, impact, sci-fi and RPG sounds, voice-overs, jingles | [CC0](https://kenney.nl/support) | None. |
| [Sonniss GDC bundles](https://sonniss.com/gameaudiogdc/) | Tens of GB of professional sound effects, a new free bundle each year | Royalty free, commercial use, no credit | For media production only. No AI or machine-learning training. |
| [Freesound](https://freesound.org/) | Huge community library of recordings and effects | [Per sound](https://freesound.org/help/faq/): CC0, CC BY or CC BY-NC (some old sounds carry a retired fourth licence) | Credit CC BY sounds; skip CC BY-NC for anything commercial. |
| [OpenGameArt](https://opengameart.org/) | Music and sound effects (and 2D/3D art) for games | Per item | Read each item's licence; some list several. |

</details>

<details>
<summary>Show the table (7 rows)</summary>

| Tool | Good for | Needs | Licence |
|---|---|---|---|
| [Audacity](https://www.audacityteam.org/) | Recording, cutting and cleaning up audio | Desktop app, any OS | GPLv3 |
| [jsfxr](https://sfxr.me/) | Retro 8-bit effects (coin, jump, laser) in one click | A browser | Free version exports WAV and allows commercial use; code is Unlicense |
| [LMMS](https://github.com/LMMS/lmms) | Making music: sequencer, synths, samples | Desktop app | GPL-2.0 |
| [SoundCraft](https://github.com/storytold/soundcraft) | A full audio workstation: recording, editing, MIDI, mixing. Pre-alpha. | macOS, Windows, Linux, FreeBSD, or a browser | Apache-2.0 |
| [LoopCraft](https://github.com/storytold/loopcraft) | Beats and songs from patterns; exports WAV, FLAC, MP3, OGG | Same | Apache-2.0 |
| [Stable Audio Open 1.0](https://huggingface.co/stabilityai/stable-audio-open-1.0) | Short sound effects and audio from a text prompt, run locally | A Hugging Face account to accept the licence | Stability AI Community License; commercial use goes through [Stability's licence](https://stability.ai/license) |
| [AudioCraft](https://github.com/facebookresearch/audiocraft) (Meta) | MusicGen and AudioGen: music and effects from text | Python; see its README | Code MIT; model weights CC BY-NC 4.0, so not for commercial work |

</details>

## AI skills for 3D

Two kinds of add-on help an AI assistant like Claude Code with 3D work.

- A **skill** is a folder of instructions and helper scripts the assistant reads when a task needs it: how to bevel hard surfaces, how to check an export, which Blender calls to avoid. It runs Blender in the background itself.
- A **connector** (an MCP server) lets the assistant drive a Blender window you have open, so you watch the scene change.

<details>
<summary>Show the table (7 rows)</summary>

| Name | What it adds | Needs | Licence |
|---|---|---|---|
| [Blender Agent Skills](https://github.com/EL4CTEO/blender-skills) | 28 skills and 45 tools: modelling, materials, rigging, animation, export checks, Gaussian splats | Blender 5.2 or 5.3, Python 3.9+. Installs as a Claude Code plugin; also Codex, Cursor and others | MIT |
| [Blender Skills (arjun988)](https://github.com/arjun988/blender-skills) | 95 skills written as a "technical art team" | A Blender connector to run anything; copy the folder into your project | MIT |
| [MCP for Blender](https://github.com/ahujasid/mcp-for-blender) | The best-known connector: an add-on in Blender plus a server the assistant talks to | Blender, `uv` | GPL-3.0 |
| [Blender's own MCP server](https://www.blender.org/lab/mcp-server/) | An official connector from blender.org's Lab | See its page | — |
| [sand3d](https://github.com/Sandflow-ai/sand3d) | Not a skill as such: give the assistant its one-file [API guide](https://github.com/Sandflow-ai/sand3d/blob/main/docs/api.md) and it writes short sand3d programs | The sand3d install above | Apache-2.0 |
| [Crafting Apps](https://getartcraft.com/) (ArtCraft) | Each app's own MCP server: the assistant paints textures, builds materials or mixes sound in the real app | The app, plus its command-line tool | Apache-2.0 |
| [text-to-cad](https://github.com/earthtojake/text-to-cad) | CAD skills: build123d parts, drawings, stress checks, 3D-print slicing, robot files | Installs a `cad` command and plugins into the agent apps it finds | MIT; sends usage stats by default |

</details>

### Why bother with a skill?

Without one, the assistant writes raw Blender Python from memory. That works for a cube and falls apart on a real object: wrong scale, broken normals, an export that loses its materials and nobody checks. A skill gives it the workflow and a way to check its own result.

The Blender Agent Skills authors ran this test themselves: six tasks, one Claude Code run each with and without the skills, same model and Blender version. Their [side-by-side comparison](https://el4cteo.github.io/blender-skills/comparison/) is worth two minutes; drag the slider on the camera. They say plainly that one pair per task can't establish typical quality, so treat it as a demo, not a benchmark.

### Before you install one

Skills and connectors run code on your machine, and Blender's Python can read and write any file you can. Read a skill before installing it, start it on a copy of your project, and keep the official repo link: MCP for Blender warns that it doesn't distribute ZIPs from any other account.

## Staying current

This page will go stale. Two lists that are kept up to date:

- [awesome-blender](https://github.com/agmmnn/awesome-blender): add-ons, AI and MCP tools, free asset libraries.
- [awesome-3d-skills](https://github.com/zhuyansen/awesome-3d-skills): AI skills for 3D, newer and smaller.

**Not checked:** Smithsonian 3D, Mixamo, Pixabay's sounds, the BBC sound effects archive and the details of Blender's MCP server. Their pages blocked my checks, so they're listed without details or left out.
