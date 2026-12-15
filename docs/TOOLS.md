# OmniForge Studio — MCP Tool & Resource Catalog

> Complete reference for all **80 MCP tools** and **2 MCP resources** exposed by **OmniForge Studio 7.0** (both Windows Desktop `OmniForge.exe --mcp` and Linux Headless `node omniforge.mjs --mcp`).
>
> Back to [README](../README.md) · [简体中文](../README.zh-CN.md)

---

## MCP Resources (2)

| Resource URI | MIME Type | Description |
| :--- | :--- | :--- |
| `omniforge://guide` | `text/markdown` | Embedded AI agent guide: best-practice workflow, coordinate conventions, expression/GLSL shader API, and cross-module connectivity. |
| `omniforge://state/summary` | `application/json` | Compact live semantic summary of active clips, 3D objects, projected screen bounding boxes, effects, and checkpoints. |

---

## Coordinate & Property Conventions

- **2D Composite Canvas**: Normalized `[0..1]`. `(0.5, 0.5)` is center, `(0, 0)` top-left, `(1, 1)` bottom-right.
- **3D World Space (Three.js / Blender-compatible)**: Right-handed, Y-up. Ground shadow plane sits at `y = -1.25`; default camera is `[0, 2.2, 6.2]` looking at `[0, 0.3, 0]`.
- **Keyframe & Expression `target` Paths**:
  - 2D clip: `"<clipId>.x"`, `"<clipId>.y"`, `"<clipId>.scale"`, `"<clipId>.rotation"`, `"<clipId>.opacity"`
  - 3D mesh/joint: `"3d:<objId>.pos.x"`, `"3d:<objId>.pos.y"`, `"3d:<objId>.rot.y"`, `"3d:<objId>.scale.x"`
  - 3D camera / IK: `"3d:camera.orbitAngle"`, `"3d:camera.pos.x|y|z"`, `"3d:camera.fov"`, `"3d:ik:<id>.target.x|y|z"`

---

## 1. Guidance, Project, Checkpoints & Visual Self-Inspection (17)

| Tool | Parameters | Description |
| :--- | :--- | :--- |
| `get_ai_manual` | — | Read the complete embedded OmniForge Studio AI Agent Manual (useful for clients without MCP Resource support). |
| `project_info` | — | Return the full current project state JSON (metadata, tracks, clips, 3D scene, effects, keyframes, expressions). |
| `scene_describe` | `time?` | Compact semantic scene summary with 2D normalized bounding boxes, 3D projected screen bounds, track states, markers, and checkpoints. |
| `layout_check` | `time?` | Detect exact 2D/3D element overlap pairs (`overlaps`) and clipped edges (`clipped`) for AI layout self-correction. |
| `image_inspect` | `path?` | Analyze an image or current rendered frame for dimensions, aspect ratio, `hasAlpha`, `avgLuma`, and top-5 dominant hex colors. |
| `project_new` | `name?, width?, height?, fps?, duration?, background?` | Create a new empty project. |
| `load_demo` | — | Load the built-in 3D + VFX + motion graphics showcase project. |
| `project_save` | `path` | Save the current project JSON (`.omniforge.json`) to disk. |
| `project_load` | `path` | Load a saved `.omniforge.json` project from disk. |
| `checkpoint_save` | `name` | Save a named project checkpoint in memory before risky edits. |
| `checkpoint_restore` | `name` | Roll back project state to a previously saved named checkpoint. |
| `checkpoint_list` | — | List all saved named checkpoints. |
| `viewport_capture` | `path?, time?, times?, grid?, showBounds?, includeBase64?` | Capture a single frame or multi-frame contact sheet PNG (with optional coordinate grid and bounding boxes). |
| `history_undo` | — | Undo the last edit. |
| `history_redo` | — | Redo the last undone edit. |
| `history_jump` | `index` | Jump directly to a specific snapshot index in the undo stack. |
| `batch_execute` | `commands` | Atomically execute multiple tool commands in sequence with automatic rollback on failure. |

---

## 2. PR Timeline Editing, Audio DSP, Auto-Ducking & Subtitles (18)

| Tool | Parameters | Description |
| :--- | :--- | :--- |
| `timeline_seek` | `time` | Seek the timeline playhead to a timestamp in seconds. |
| `timeline_play` | `playing` | Start or pause timeline playback. |
| `clip_add` | `id?, type, name?, trackId?, start?, duration?, src?, x?, y?, scale?, rotation?, opacity?, blendMode?, text?, fontSize?, color?, shape?, props?` | Add a clip (`3d_scene`, `video`, `image`, `audio`, `text`, `shape`, `particles`, `paint`, `adjustment`, or `null`) with 17 blend modes. |
| `clip_update` | `id, patch` | Update properties of an existing timeline clip. |
| `clip_split` | `id, time` | Razor-split a clip into two at the specified timestamp. |
| `clip_delete` | `id` | Delete a clip and its associated keyframes. |
| `clip_ripple_delete` | `id, allTracks?` | Delete a clip and automatically shift subsequent clips earlier to close the gap. |
| `track_set` | `trackId, muted?, solo?, locked?, name?` | Update track Mute (M), Solo (S), Lock state, or name. |
| `marker_add` | `id?, time?, name?, color?, comment?` | Add or update a timeline marker at a timestamp. |
| `marker_delete` | `id` | Delete a timeline marker by ID. |
| `transition_add` | `clipId, edge?, style, duration?` | Apply smooth in/out transitions (`fade`, `zoom`, `slideLeft/Right`, `wipeLeft/Right/Up/Down`, `crossBlur`, `flash`). |
| `subtitle_add_srt` | `srt, trackId?, y?, fontSize?, color?, template?` | Parse an SRT subtitle string and batch-create styled text clips (`clean_bottom`, `cinema_bar`, `neon_pop`, `minimal_mono`, `callout_box`). |
| `audio_mix_set` | `masterVolume?, bpm?, clipId?, volume?` | Configure master volume, BPM beat grid, or individual clip volume. |
| `audio_fx_set` | `clipId, fadeIn?, fadeOut?, pan?, eq?, compressor?` | Configure per-clip audio DSP chain: 3-band EQ, compressor, stereo pan, and fade in/out. |
| `audio_duck_set` | `clipId, triggerClipId, duckDb?, attack?, release?` | Configure automatic sidechain ducking on a music bed when dialogue plays. |
| `audio_generate` | `id?, kind, bpm?, freq?, start?, duration?, volume?` | Generate a procedural audio track (`beat`, `ambient`, `chime`, `sine`) audible live and exported as AAC. |
| `audio_analyze` | `path?, silenceDb?, minSilenceSec?, addMarkers?` | Analyze duration, peak/RMS dB, silence intervals (for auto-jump-cuts), and beat onset timestamps. |
| `media_probe` | `path` | Inspect local image, video, or audio metadata (dimensions, duration, sample rate, channels). |

---

## 3. AE Keyframes, Parenting, Curves, LUTs & GLSL Shaders (14)

| Tool | Parameters | Description |
| :--- | :--- | :--- |
| `keyframe_set` | `target, time, value, easing?` | Set an animated keyframe (`linear`, `easeIn`, `easeOut`, `easeInOut`, `elastic`, `bounce`, `step`, or `cubic-bezier(x1,y1,x2,y2)`). |
| `keyframe_delete` | `target, time?` | Delete a single keyframe or all keyframes on a target property. |
| `clip_parent` | `clipId, parentId?, anchorX?, anchorY?` | Bind 2D AE-style layer parenting (including `null` controllers) and set transform anchor point. |
| `expression_set` | `target, expression` | Bind a procedural/audio-reactive expression (`wiggle`, `loopOut`, `valueAtTime`, `beat`, `bass`, `mid`, `treble`, `rms`). |
| `text_animate` | `clipId, style, duration?` | Apply kinetic typography animations (`typewriter`, `pop_in`, `slide_up`, `fade_scale`, `beat_pulse`). |
| `effect_add` | `targetId?, type, params?` | Add a post-processing, color, or compositing effect to a clip or `master`. |
| `effect_update` | `targetId?, effectId, params?, enabled?` | Update parameters or toggle an existing effect. |
| `effect_remove` | `targetId?, effectId` | Remove an effect from a clip or `master`. |
| `shader_add` | `targetId?, preset?, fragment?, params?` | Attach a real-time WebGL2 custom GLSL fragment shader or preset (`crt`, `liquid`, `neon_edge`, `halftone`, `radial_blur`, `cyber_grade`). |
| `color_grade_set` | `targetId?, exposure?, contrast?, saturation?, temperature?, tint?, lift?, gamma?, gain?` | Apply 3-way Lift/Gamma/Gain and Exposure/Temp/Tint grading. |
| `color_curves_set` | `targetId?, master?, r?, g?, b?` | Apply RGB tone curves (`Master`/`R`/`G`/`B` control points in `[0..1]`). |
| `lut_apply` | `targetId?, path?, cubeText?, intensity?` | Apply an Adobe `.cube` 3D LUT with trilinear interpolation. |
| `scope_analyze` | `time?` | Analyze rendered frame luminance, RGB averages, shadow/midtone/highlight distribution, and 64-bin histograms. |
| `preset_apply` | `category, name, targetId?, text?` | Apply curated lighting, color grading, PBR material, or motion graphics presets in one call. |

---

## 4. PS Painting, Brush Presets, Masks, Layer Styles & Filters (6)

| Tool | Parameters | Description |
| :--- | :--- | :--- |
| `paint_ops` | `clipId?, ops` | Programmatic 2D paint canvas (`clear`, `fill`, `gradient`, `brush`, `rect`, `circle`, `line`, `polygon`, `path`, `text`, `blur`, `invert`, `floodFill`, `cloneStamp`, `noise`, `image`). |
| `brush_preset_save` | `name, size?, color?, opacity?, hardness?, glow?, blendMode?` | Save a reusable brush preset for `paint_ops`. |
| `brush_preset_list` | — | List all saved brush presets in the current project. |
| `layer_mask_set` | `clipId, shape, x?, y?, w?, h?, feather?, points?, pathD?, scale?, tx?, ty?, matteClipId?, matteMode?, invert?` | Set a feathered vector mask (`rect`, `circle`, `polygon`, `path`) or AE Alpha/Luma Track Matte. |
| `layer_style_set` | `clipId, stroke?, outerGlow?, innerGlow?, dropShadow?, colorOverlay?, gradientOverlay?, clear?` | Apply non-destructive PS Layer Styles to any clip. |
| `ps_filter_apply` | `targetId?, filter, params?` | Apply 22 PS-style pixel filters (`sharpen`, `unsharpMask`, `emboss`, `edgeDetect`, `hsl`, `desaturate`, `invert`, `posterize`, `threshold`, `pixelate`, `levels`, `channelMixer`, `sepia`, `solarize`, `vignette`, `filmGrain`, `boxBlur`, `motionBlur`, `radialBlur`, `swirl`, `halftone`, `oilPaint`). |

---

## 5. Blender 3D Modeling, CSG, UV, Rigging, IK & Camera (17)

| Tool | Parameters | Description |
| :--- | :--- | :--- |
| `mesh_create` | `id?, name?, kind, params?, pos?, rot?, scale?, parentId?, material?, proceduralTexture?` | Create 19 3D geometry types (`box`, `sphere`, `cylinder`, `cone`, `torus`, `torusKnot`, `plane`, `icosahedron`, `ring`, `extrude`, `lathe`, `tube`, `terrain`, `scatter`, `particles3d`, `svg`, `joint`, `glb`, `obj`). |
| `mesh_modify` | `id, pos?, rot?, scale?, material?, proceduralTexture?, modifier?` | Update transform, PBR material, procedural texture, or 11 modifiers (`twist`, `bend`, `taper`, `noiseDisplace`, `wave`, `smooth`, `mirror`, `array`, `subdivide`, `solidify`, `decimate`). |
| `mesh_uv_project` | `meshId, mode, scale?` | Apply automatic Smart Box, Planar, Cylindrical, or Spherical UV projection. |
| `mesh_boolean` | `targetId, toolId, operation, keepTool?, newId?` | Perform real BSP-CSG 3D booleans (`union`, `subtract`, `intersect`). |
| `mesh_parent` | `childId, parentId?` | Set or clear parent-child transform hierarchy between 3D objects. |
| `mesh_bind_texture` | `meshId, clipId?, channel?, uvRepeat?, bumpScale?` | Bind any live 2D paint/image/video clip to a 3D mesh PBR channel (`map`, `roughnessMap`, `metalnessMap`, `bumpMap`, `emissiveMap`). |
| `rig_create_joint` | `id?, name?, pos?, rot?, parentId?, children?` | Create an articulated 3D pivot joint node and optionally mount child meshes. |
| `rig_ik_set` | `id?, rootJointId, midJointId, endJointId?, targetPos?` | Bind an analytic 2-bone Inverse Kinematics solver to articulated 3D joints. |
| `svg_import_3d` | `id?, name?, svg?, pathD?, depth?, scale?, pos?, material?` | Parse an SVG graphic or path `d` and extrude it into a beveled 3D mesh. |
| `scene3d_clone` | `id, newId?, name?, offset?, rotOffset?, scale?` | Clone an existing 3D object with optional transform offset. |
| `scene_layout_auto` | `ids, mode, spacing?, radius?, columns?` | Auto-arrange 3D objects or 2D clips in `grid`, `circle`, `line`, or `stack` formation. |
| `light_add` | `id?, kind, color?, intensity?, pos?` | Add or update a 3D scene light. |
| `camera_set` | `pos?, target?, fov?` | Set 3D camera position, target, and field of view. |
| `scene3d_delete` | `id` | Delete a 3D object or light. |
| `environment_set` | `grid?, studioIBL?, shadows?, skyPreset?, fog?, toneMapping?, exposure?, background?` | Configure 3D studio environment, distance fog, IBL, and tone mapping (`ACESFilmic`, `Reinhard`, `Linear`, `None`). |
| `camera_animate` | `style, start?, duration?, amount?` | Generate cinematic 3D camera motion (`orbit`, `dolly_in`, `dolly_out`, `pan_left`, `pan_right`, `crane_up`, `handheld`). |
| `camera_frame_all` | `ids?, azimuthDeg?, elevationDeg?, padding?, fov?` | Compute exact 3D bounding box and auto-frame camera with zero clipping. |

---

## 6. Export & Pure-Local Automation Pipelines (8)

| Tool | Parameters | Description |
| :--- | :--- | :--- |
| `export_video` | `path, fps?, width?, height?, duration?` | Render the full timeline to an H.264 + AAC dual-track MP4 file. |
| `export_audio` | `path, duration?` | Export 16-bit PCM Stereo `.wav` mixdown (including EQ, compressor, pan, fades, and auto-ducking). |
| `export_image` | `path, time?` | Render a composite frame to PNG. |
| `export_3d` | `path, format?` | Export the 3D scene as `.glb`, `.obj`, or `.stl`. |
| `video_edit_pipeline` | `clips, outPath, width?, height?, fps?, bgmPath?, bgmVolume?, srt?, subtitleTemplate?, colorGrade?` | Single-call local video assembly pipeline (trim, speed, transitions, BGM, SRT subtitles, color grade, and MP4 export). |
| `scene_detect` | `threshold?, stepSec?, addMarkers?` | Frame-difference scene-cut detector across the timeline; optionally inserts `Cut_N` markers. |
| `image_pipeline` | `inputPath?, outPath, ops, format?, quality?, autoImport?` | Chained local 2D image processing pipeline (`resize`, `crop`, `rotate`, `flip`, `blur`, `sharpen`, `remove_bg`, `composite`, `text`, `fit_aspect`, etc.). |
| `physics_bake` | `ids?, duration?, fps?, gravity?, restitution?, floorY?` | Deterministic rigid-body gravity, floor bounce, and sphere-collision solver baked directly to 3D position keyframes. |
