# ChatGPT Animation Skill

## Purpose
Create short-form animated videos for Reels, TikTok, and YouTube Shorts from a brief, script, reference image, or storyboard.

## Workflow
1. Extract the concept, audience, duration, aspect ratio, and visual style.
2. Produce a concise creative brief and shot list.
3. Write the narration, on-screen text, and sound direction.
4. Generate a production spec in JSON.
5. Build or adapt the animation using HTML/CSS/JavaScript, SVG, Canvas, Three.js, GSAP, or an available video-generation tool.
6. Render a 1080x1920 vertical master at 30 fps unless another format is requested.
7. Check safe areas: keep important text away from the top 250 px, bottom 350 px, and side margins.
8. Review pacing, readability, visual continuity, and audio timing.
9. Export an MP4 and a contact-sheet preview when the environment supports rendering.

## Default creative rules
- Hook the viewer within the first 1–2 seconds.
- Use one clear idea per scene.
- Keep captions short and readable on mobile.
- Use strong transitions, but avoid visual noise.
- Match color, lighting, typography, and character design across shots.
- Preserve user-provided characters, logos, and brand references exactly unless changes are requested.

## Output
Return:
- Creative concept
- Script and voiceover
- Shot-by-shot storyboard
- Animation specification
- Production/render instructions
- QA checklist
- Final file paths or tool actions, when available

## Example request
"Create a 25-second vertical animation explaining why people procrastinate, using playful 2D line art and Indonesian captions."
