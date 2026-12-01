<div align="center">

# Playblast-to-Render (P2R)

**A hybrid AI-assisted rendering and compositing pipeline for 3D artists.**

From artist-authored animation to reference-guided rendering and modular compositing in ComfyUI.

`Maya` · `ComfyUI` · `Generative AI` · `3D Animation` · `VFX`

[Visual results](#01--visual-results) · [Workflows](#02--download-workflows) · [Getting started](#04--getting-started)

Developed by **3dArtistWhoCanCode**

</div>

---

## Overview

P2R explores a hybrid production approach that uses traditional 3D animation as the foundation for generative video. Artists provide the motion, staging, camera and visual references; generative models assist with rendering, while independent post-processing modules support selective edits and compositing.

Developed through the animated short *Beyond the Glass*, with underwater character interaction and winter fisherman shots as initial use cases. The original shot workflows were used in Comfy Cloud. The generalized release workflows still require end-to-end execution testing.

## 01 / Visual results

### Underwater scene

A character interaction shot used to explore reference-guided rendering, object-specific material editing, depth-based atmosphere and final compositing.

<!-- Optional: insert a GitHub-generated video attachment URL here on its own line for an inline breakdown player. -->

| Original playblast | AI render | Final composite |
| --- | --- | --- |
| [View video](underwater/playblast.mp4) | [View video](underwater/ai_render.mp4) | [View video](underwater/final_composite.mp4) |

**Breakdowns:** [Playblast → AI render](underwater/playblast_to_render_breakdown.mp4) · [AI render → Final composite](underwater/render_to_composite_breakdown.mp4)


https://github.com/user-attachments/assets/33fc3f94-fdf7-4eef-a36b-443f6b8f0cc1



https://github.com/user-attachments/assets/87499146-d224-4b35-9725-2eba24d2b468


### Fisherman scene

A winter miniature scene exploring character identity, environment continuity and the interaction between a fisherman, fishing rig and suspended handbag.

<!-- Optional: insert a GitHub-generated video attachment URL here on its own line. -->

| Original playblast | AI render |
| --- | --- |
| [View video](fisherman/playblast.mp4) | [View video](fisherman/ai_render.mp4) |

**Breakdown:** [Playblast → AI render](fisherman/playblast_to_render_breakdown.mp4)


https://github.com/user-attachments/assets/007d9b5b-ca9b-4295-9f39-dae499387f9f



## 02 / Download workflows

### P2R Core — Generative rendering

The essential reference-guided rendering workflow, from playblast and visual references to a beauty video using Seedance 2.0.

[Open workflow JSON](workflows/P2R_Core.json) (use the file page’s download button)

![P2R Core workflow](p2r_core_workflow.png)

### P2R Studio — Rendering and compositing

Core plus independent modules for SAM3 object mattes, relative depth extraction, selective material editing, depth-based atmosphere and optional video enhancement.

[Open workflow JSON](workflows/P2R_Studio.json) (use the file page’s download button)

![P2R Studio workflow](p2r_studio_workflow.png)

## 03 / Pipeline architecture

```mermaid
flowchart TD
    A[3D playblast] --> C[Reference-guided rendering]
    B[Beauty frames / asset sheets / environment] --> C
    C --> D[Beauty video]
    D --> E[SAM3 object mattes]
    D --> F[Depth Anything V2]
    D --> G[Wan VACE selective editing]
    E --> G
    G --> H[Depth-based atmosphere]
    F --> H
    H --> I[Optional Topaz enhancement]
    I --> J[External final compositing]
```

The Studio modules are **independent, manually staged workflows**, not a single automatically connected end-to-end graph. Export and re-upload the approved video and matching passes as needed. External compositing (e.g., After Effects track mattes and camera lens blur) is not included in the JSON.

## 04 / Getting started

1. Open [Comfy Cloud](https://cloud.comfy.org/) and import the Core or Studio workflow JSON into the canvas (not API format).
2. Replace all placeholder media needed by the chosen module with your own files. Media and model weights are not bundled.
3. Load the **same** playblast into both video input loaders. The duration branch converts the loaded duration to an integer; confirm that it matches the intended shot length and the API's supported limits. For non-integer or unsupported durations, adjust the duration input manually.
4. Load the seven reference images below. Edit the scene description and reference roles in the Seedance prompt; if changing the number of references, update the connections and prompt together.
5. Select the desired resolution, aspect ratio and seed. Review the cost before submitting an API job.
6. Run the beauty render and review motion, geometry, materials and background continuity before proceeding.

| Input | Reference |
| --- | --- |
| video_1 | Artist-authored playblast / AO previs |
| image_1 | First beauty frame; primary style and lighting |
| image_2 | Last beauty frame; ending pose and composition |
| image_3 | Primary character or character/prop interaction reference |
| image_4 | Secondary character or additional character reference |
| image_5 | Main prop design and material reference |
| image_6 | Prop detail or attachment reference |
| image_7 | Clean environment plate |

### Studio modules

**Cost control:** the release draft starts with only the beauty Save Video output active. Other save/combine outputs are muted (Never mode). For each subsequent stage, mute the beauty output and enable only the intended output (Always mode), or use partial execution if available. Check the queue before running. Re-enable additional outputs only when deliberately needed.

| Stage | Model / method | Output |
| --- | --- | --- |
| Generative rendering | Seedance 2.0 reference-to-video | Beauty video |
| Object segmentation | SAM3 text and interactive points | Grayscale object matte videos |
| Depth extraction | Depth Anything V2 | Relative depth video |
| Selective object editing | Wan 2.1 VACE 14B + masked composite | Edited beauty |
| Depth atmosphere | Inverted depth, squared falloff, remapped density | Atmospheric beauty |
| Resolution enhancement | Topaz Starlight Precise 2.5 | Optional 1080p output |

- **Segmentation:** replace the example text prompt with the object name; redraw positive/negative points on the first frame for interactive tracking. Verify thin structures, edges and temporal consistency.
- **Depth:** use the same approved beauty video as the matte inputs. Depth is relative, not calibrated world distance. Inversion assumes near is white and far is black.
- **Selective edit:** load the beauty, corresponding white-on-black object mask and appearance reference. The provided VACE and compositing defaults target 1280 × 720. Adjust size and generation length to match your shot; use the model's supported `4n + 1` frame length, and verify the trimmed result has the exact input frame count before compositing. Shorter tests are recommended. The original graph reads the loaded beauty frame count for final trimming.
- **Atmosphere:** load the approved edited beauty and matching depth. Default dimensions are 1280 × 720. Fog opacity is based on squared inverted depth, with a maximum of 0.4. Adjust color, resolution and strength as needed.
- **Upscale:** Topaz defaults to 1080p, interpolation disabled. Skip this step if the input is already at the desired resolution or enhancement changes the design. Compare against ordinary resampling.

At every stage match the source, masks and depth in spatial alignment, frame count, aspect ratio and FPS. Core and Studio render defaults are 1080p; Studio post-processing defaults are 720p, so adjust them consistently or choose a 720p render for that path.

## 05 / Requirements

The source export used ComfyUI frontend 1.61.11 in Comfy Cloud. Local compatibility and exact backend versions have not been verified.

- ComfyUI with video support, current subgraph support and access to the Seedance 2.0 partner/API node.
- ComfyUI-KJNodes (Set/Get, batch indexing and mask remapping), ComfyUI-VideoHelperSuite, ComfyMath (`CM_FloatToInt`).
- Studio additionally uses ComfyUI-SAM3, ComfyUI-DepthAnythingV2 and `Image Blank` (WAS Node Suite; verify provider in Manager), plus Wan VACE core nodes and Topaz API access.
- Studio model filenames: `models/sam3/sam3.pt`, `depth_anything_v2_vitl_fp32.safetensors`, `wan2.1_vace_14B_fp16.safetensors`, `Wan21_CausVid_14B_T2V_lora_rank32.safetensors`, `umt5_xxl_fp8_e4m3fn_scaled.safetensors`, `wan_2.1_vae.safetensors`.

Seedance and Topaz require supported API access and may incur credits. Model availability and VRAM requirements depend on the environment. Install missing nodes using trusted sources; see [Credits](CREDITS.md).

## 06 / Known limitations

This is an experimental artist-directed pipeline, not a deterministic physically based renderer. Generative models may alter geometry, motion, textures, or lighting; masks and depth can flicker or misidentify objects. Always review each shot. The workflow JSON files do not bundle source scene assets, credentials or model weights. The example videos are provided separately for demonstration; they are not required to run the workflows.

## Acknowledgments & License

P2R is an independently adapted and integrated production pipeline built upon the following ComfyUI workflows:

- [Seedance Playblast2Render](https://comfy.org/hub/workflows/seedance-playblast2render-ef543bd4a773/)
- [SAM3 — Video Masking via Text Prompts](https://comfy.org/hub/workflows/sam3-video-masking-via-text-prompts-0a6672ca248d/)
- [Video to Depth Map](https://comfy.org/hub/workflows/video-to-depth-map-b4577f326660/)
- [Wan2.1 VACE Inpainting](https://comfy.org/hub/workflows/wan2-1-vace-inpainting-a1bb55d904c9/)
- [Video Upscale — Topaz Starlight Precise 2.5](https://comfy.org/hub/workflows/video-upscale-topaz-starlight-precise-2-5-1c77e82713b7/)
- [VFX Utilities — Interactive SAM3 Mask Extraction](https://comfy.org/hub/workflows/vfx-utilities-be0889296f65/)
Redistribution of adaptations of these five workflows has been confirmed by Comfy Org Support under the MIT License.

Special thanks to the Comfy Org team for their support and contributions to the creative technology community.

See [LICENSE](LICENSE) and [CREDITS.md](CREDITS.md) for further details.
