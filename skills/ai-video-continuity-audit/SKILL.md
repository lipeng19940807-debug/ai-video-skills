---
name: ai-video-continuity-audit
description: Use when auditing or fixing consistency across an AI video project's script, shot outline, character/scene/prop assets, storyboards, generated reference images, and video execution prompts. Trigger for requests about whether storyboards match assets, whether characters drift, whether shot docs align with scripts, or when updating assets/storyboards to preserve continuity.
---

# AI Video Continuity Audit

Use this skill to check and repair continuity across AI video production files.

## Core Rule

Use assets as the visual source of truth unless an asset contradicts the script's locked story logic. If a storyboard or video prompt conflicts with a locked asset, update the storyboard/prompt first. Only revise the asset when the asset breaks the script, world rules, or production standard.

## Read Order

1. Project rules: `AGENTS.md`, project README, visual standards.
2. Asset truth: character cards, asset packs, scene cards, prop cards, asset inventory.
3. Story truth: episode script and shot outline.
4. Production truth: storyboard docs, storyboard images, video execution prompts, upload instructions.
5. Prior/next continuity: previous ending frame and next opening frame when relevant.

## Audit Matrix

For each shot, check:

| Layer | Questions |
|---|---|
| Script | What must happen? What must not be revealed yet? |
| Shot outline | Does the shot task, time range, dialogue, and transition match the script? |
| Assets | Which character, scene, and prop anchors are non-negotiable? |
| Storyboard image | Do visible characters match the asset anchors: face, body type, clothing, limbs, weapons, props, scale? |
| Storyboard doc | Does the written panel sequence match the image and shot outline? |
| Video prompt | Does the prompt preserve the same anchors, timing, dialogue, motion, and forbidden items? |
| Continuity | Does the first frame inherit the previous shot and does the last frame prepare the next shot? |

## Visual Anchor Checklist

Always extract 3-7 anchors per recurring element:

- Character: age/role, body type, face/eye anchors, clothing, mechanical parts, weapon/prop, behavior mode.
- Scene: time of day, light direction, major structures, entry/exit, fixed objects, color accents.
- Prop: shape, material, wear, interface/connector, scale, color, story function.

Keep these anchors short and reusable. Put them into `必须保持` and `禁止` sections in video prompts.

## Conflict Handling

Classify each mismatch:

- **Critical**: wrong character identity, wrong body type, wrong parent-machine form, premature lore reveal, wrong aspect ratio, unusable first/last-frame transition.
- **Major**: wrong prop condition, missing key limb/weapon, wrong scene, inconsistent damage state, dialogue/prompt contradicts script.
- **Minor**: label wording, nonessential color drift, small layout issue, redundant reference.

Repair order:

1. Fix text-only prompt/doc mismatches first.
2. If the image itself shows the wrong identity or unusable reference, generate a new versioned image; do not overwrite the old one.
3. Update all consuming docs to reference the new version.
4. Mark old assets as留档/draft/deprecated when they should not be uploaded.
5. Add or update a short consistency-check note listing findings and changes.

## Output Pattern

When reporting back, include:

- Files checked.
- Critical mismatches found.
- What was changed, with versioned asset names.
- Any remaining risk that could only be verified after video generation.

Do not claim completion until you have re-searched the relevant terms and verified the changed files point to the intended assets.
