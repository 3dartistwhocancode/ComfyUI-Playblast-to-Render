# Playblast-to-Render (P2R)

**A hybrid AI-assisted rendering and compositing pipeline for 3D artists.**

P2R bridges traditional 3D animation and generative video through ComfyUI. It starts with an artist-authored playblast and rendered reference frames, using them to guide visual development and motion while retaining artist control through modular post-processing.

Developed through the animated short *Beyond the Glass*, with underwater character interaction and winter fisherman shots as initial use cases. The original shot workflows were used in Comfy Cloud; these generalized release drafts still require an import and execution test.

## Workflows

| Workflow | Purpose |
| --- | --- |
| [P2R Core](workflows/P2R_Core.json) | Reference-guided playblast-to-render with Seedance 2.0 |
| [P2R Studio](workflows/P2R_Studio.json) | Core plus independent segmentation, depth estimation, selective video editing, atmosphere and enhancement modules |

## Pipeline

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

## Getting started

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

## Studio modules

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

## Requirements

The source export used ComfyUI frontend 1.61.11 in Comfy Cloud. Local compatibility and exact backend versions have not been verified.

- ComfyUI with video support, current subgraph support and access to the Seedance 2.0 partner/API node.
- ComfyUI-KJNodes (Set/Get, batch indexing and mask remapping), ComfyUI-VideoHelperSuite, ComfyMath (`CM_FloatToInt`).
- Studio additionally uses ComfyUI-SAM3, ComfyUI-DepthAnythingV2 and `Image Blank` (WAS Node Suite; verify provider in Manager), plus Wan VACE core nodes and Topaz API access.
- Studio model filenames: `models/sam3/sam3.pt`, `depth_anything_v2_vitl_fp32.safetensors`, `wan2.1_vace_14B_fp16.safetensors`, `Wan21_CausVid_14B_T2V_lora_rank32.safetensors`, `umt5_xxl_fp8_e4m3fn_scaled.safetensors`, `wan_2.1_vae.safetensors`.

Seedance and Topaz require supported API access and may incur credits. Model availability and VRAM requirements depend on the environment. Install missing nodes using trusted sources; see [Credits](CREDITS.md).

## Limitations

This is an experimental artist-directed pipeline, not a deterministic physically based renderer. Generative models may alter geometry, motion, textures, or lighting; masks and depth can flicker or misidentify objects. Always review each shot. The workflow does not include project assets, renders, credentials or model weights. Examples and further documentation can be added after clearance for public sharing.

## Credits and licensing

P2R adapts existing ComfyUI workflows and combines them into a shot-oriented production workflow. See [CREDITS.md](CREDITS.md). The upstream license audit is pending; do not treat this draft as granting redistribution rights. Third-party nodes, models and services retain their own terms.
