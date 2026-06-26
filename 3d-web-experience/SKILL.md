---
name: 3d-web-experience
description: Build interactive browser-based 3D experiences, product scenes, and motion-led web interfaces with three.js or React Three Fiber.
---

# 3D Web Experience

Use this skill when the user wants a 3D interface, WebGL scene, product showcase, or interactive motion experience in the browser.

## When to use

Use for landing pages with 3D hero moments, product configurators, immersive scenes, scroll-driven motion, and interactive visual demos.

## Instructions

1. Define the experience goal, interaction model, and performance budget.
2. Choose the simplest rendering path that fits the task, usually three.js or React Three Fiber.
3. Keep scene structure modular: camera, lighting, assets, controls, animation, and UI overlays should be separate concerns.
4. Use lightweight geometry and optimize asset sizes, draw calls, and responsiveness.
5. Make the 3D work support the interface, not replace it.
6. Verify interaction, responsiveness, and fallback behavior on smaller screens and slower devices.
7. Prefer a strong single scene over many competing effects.

## Reference

For implementation and performance guidance, see [webgl-checklist.md](references/webgl-checklist.md).
