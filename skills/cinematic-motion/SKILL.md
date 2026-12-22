---
name: cinematic-motion
description: Plan, direct, create and review cinematic video, Google Flow or Veo prompts, reference images, animations, 3D scenes, scroll-driven websites and motion graphics.
---

# Cinematic direction and motion

## Preproduction

- Establish the intended story or interaction, medium, audience, duration, framing, deliverables and device constraints. Consult the [visual-design skill](../visual-design/SKILL.md) for art direction.
- Use the project’s actual artwork and reference materials for consistency. Specify subject design, environment, lens or view, light direction, color, atmosphere, and spatial layout.
- Plan shots before generating clips. For each shot record purpose, opening and ending compositions, camera path, subject action, environment motion, lighting continuity, duration, audio policy, and how it connects to adjacent shots.
- Prepare reference stills first. Use separate character, object, environment, and start/end frames as needed. Present the references for approval when requested. Maintain the same scale, silhouette, materials, and architectural details across shots.
- Keep each shot's action achievable in its duration. Favor a deliberate camera move, one clear point of attention, physically plausible movement, and stable objects. Avoid random dramatic effects, constant camera shaking, artificial morphing, shape drift, floating props, inconsistent lighting and unrelated transitions.

## Prompting external video generators

- Verify the selected model's current supported inputs and output options through its official docs. Do not assume fixed durations, resolutions, audio controls or first/last-frame support.
- Give the user a clear shot ID, required references and a provider-ready prompt. Include the visual goal; subject and environment; starting composition; specific camera movement; subject/environment motion; ending composition; lighting and texture; timing and continuity; forbidden artifacts; and audio instructions.
- If the output needs exact UI or typography, composite it separately. Do not trust generated frames for precise logos, text, or actual game mechanics.
- In Google Flow, use the supported image reference, ingredient, or frame workflow that fits the shot. Specify when a clean start/end or a seamless loop is required, and inspect actual output before calling it seamless.
- Follow the project's sound policy. For projects requiring halal non-musical audio, use silence or permitted natural/mechanical sound effects only; prohibit music, instruments, and rhythmic scores. Do not rely on a silent prompt alone: check the audio track or strip it as appropriate.
- Never claim a video or reference frame has been generated, reviewed, downloaded, or integrated unless that happened.

## Interactive web and game scenes

- Use video for controlled atmosphere and cinematic sequences. Use real 3D, canvas, or DOM state for interactions needing camera freedom or object response. Do not pretend a passive video is interactive 3D.
- Design scene transitions and scroll progress explicitly. Keep controls and content readable and operable during transitions. Avoid trapping scrolling or disabling native gestures. Use meaningful pointer, touch and keyboard responses.
- Load a lightweight poster or initial scene first, defer distant clips and expensive 3D code, keep resolution and geometry appropriate for devices, and pause invisible media/render loops. Select compact formats with compatible fallbacks. Preserve aspect ratio and important subjects on mobile, with an alternate crop or composition if necessary.
- Honor reduced-motion preferences and provide a useful static or low-capability experience including when WebGL or autoplay is unavailable. Audio must start and remain governed by user choice and the project’s rules.
- Verify actual footage at the beginning, middle and end, across cut points and loop boundaries. Look for temporal artifacts, inconsistent objects, unwanted text/audio, timing mistakes and readability on the intended device.
- For integration, inspect desktop and mobile browser output, seek/scroll behavior, frame pacing, load/network behavior, fallback, and controls. Measure performance where possible. Fix issues before delivery and disclose unverified aspects.
