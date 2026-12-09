# ChatGPT and Antigravity Usage

This repository contains the upstream Claude animation skills plus portable adapters for other agent environments.

## ChatGPT

Use the instructions in `skills/chatgpt-animation/SKILL.md` as the animation-production workflow. ChatGPT can use the workflow to create:
- scripts
- storyboards
- JSON animation specifications
- HTML/SVG/Canvas/Three.js prototypes
- render instructions
- review checklists

For final rendering, use a connected coding environment with Node.js, Python, and FFmpeg.

## Antigravity

Use `skills/antigravity-animation/SKILL.md` as the project-generation and QA workflow. Antigravity should create a runnable project, render a preview, inspect it, and then export the final video.

## Upstream skills

The original skills are available at:
https://github.com/artemnovitckii/claude-animation-skills

After cloning this repository, initialize the upstream dependency:

```bash
git submodule update --init --recursive
```
