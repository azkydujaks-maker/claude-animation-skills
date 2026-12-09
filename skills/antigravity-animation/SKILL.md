# Antigravity Animation Skill

## Purpose
Plan and produce code-driven animations in an Antigravity or agentic development workspace.

## Agent behavior
Act as a director, motion designer, technical artist, and QA reviewer. Convert an idea into a runnable animation project instead of returning only a prompt.

## Workflow
1. Inspect the workspace and identify the available renderer, package manager, fonts, and media tools.
2. Create a project folder with:
   - README.md
   - spec.json
   - src/
   - public/
   - render script
   - output/
3. Define the visual system: canvas, grid, palette, typography, camera, lighting, transitions, and timing.
4. Implement the animation with the smallest reliable stack:
   - SVG/Canvas for 2D motion
   - GSAP for timeline animation
   - Three.js for 3D scenes
   - FFmpeg for encoding and compositing
5. Run a preview render before the final render.
6. Inspect rendered frames or contact sheets and correct clipping, broken faces, inconsistent objects, unreadable captions, and unsafe areas.
7. Render the final deliverable in the requested aspect ratio and frame rate.
8. Document how to rerun and modify the project.

## Default formats
- Reels/TikTok/Shorts: 1080x1920, 30 fps
- Landscape explainer: 1920x1080, 30 fps
- Square social post: 1080x1080, 30 fps

## Required output
- Working source files
- Render command
- Preview/contact sheet
- Final MP4
- Modification notes
- Known limitations

## Quality gate
Do not mark the task complete until the animation has been rendered and checked for:
- safe-area violations
- text readability
- frame tearing or missing assets
- inconsistent scale and lighting
- abrupt audio or transition cuts
- accidental logo or character changes
