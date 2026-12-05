# Changelog

## 0.1.4

- Fix the entire node pack failing to load after updating ComfyUI to 0.46.3. Camera helpers now load from nodes_camera, with a fallback to their previous nodes_gaussian_splat location for older ComfyUI versions.
- Keep nested dependency import failures visible instead of masking them as a camera compatibility fallback.

## 0.1.3

- Add a separate mask detail workflow with optional camera repair prompt optimization based on SHARP GUI.
- Default to the original English prompt. The lazy switch skips the optimizer when disabled.
- Read the target camera view and original reference, request concise English repair details and append viewpoint, orientation and occlusion constraints.
- Display the actual prompt in the repair dependency chain, including repaired trajectory frames. Unload the optimizer after inference.
- Document the two workflow choices, optimizer models and runtime requirements. Extend the setup checker to discover GGUF selections.

## 0.1.2

- Restore the original English camera-view repair prompt with explicit references to facial, hair, hand, clothing and accessory details.

## 0.1.1

- Publish a single mask detail workflow as the supported entry point.
- Add actual matched input/render/repair comparisons and populated workflow screenshots to both READMEs.
- Include media provenance and camera settings.

## 0.1.0

Initial public release.
- Interactive Gaussian camera, click-to-pivot, roll, dolly zoom and full-screen preview.
- Qwen Image 2.1 Turbo INT8 and Splat Repair integration.
- Masked detail refinement, reference upload/crop and independent reference sampling.
- Target-proportional canvas and conservative default detail strength.
- Camera keyframes, interpolated poses, sequential PNG export and transforms.json.
- Preview release/restore and optional release before single-image repair.
- Portable SHARP environment selection, sanitized workflows and read-only setup checker.
