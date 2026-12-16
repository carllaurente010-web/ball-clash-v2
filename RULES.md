# Ball Clash V2 — Project Rules

These rules apply to every future update to this repository.

## 1. Inspect Before Editing
- Read this file and inspect the existing project files before making changes.
- Understand how the current systems, heroes, skills, effects, animations, and UI are connected.
- Check whether a feature already exists before adding anything.
- Do not guess how the project works. Follow the patterns already used in the code.

## 2. Protect Existing Work
- Do not delete, replace, rewrite, or remove existing files or systems unless the owner explicitly asks.
- Do not overwrite the main game with a partial or newly generated replacement.
- Keep the current working version intact.
- Before a major change, make a backup or use a separate branch/copy.
- Preserve existing progress, saves, settings, unlocks, and player data.
- Make focused changes and explain exactly which files were changed.

## 3. No Duplicate Features
- Do not add systems, menus, abilities, heroes, forms, effects, or UI that already exist.
- Search the whole project before implementing a new feature.
- Extend existing systems where possible instead of creating a second version.
- Do not add placeholder features or fake buttons that do nothing.

## 4. Original Hero Design
- Give every hero their own recognizable appearance and identity.
- Do not copy another hero's face, profile, skill design, awakening, or animation.
- Match each hero's abilities and visual effects to their own established character design.
- Do not reuse another hero's complete skill or awakening presentation.
- Keep hero names, skills, forms, and unlock information consistent across every relevant section.

## 5. Skills, Forms, Effects, and Animation
- Skills must have working behavior, not just visual effects.
- Use clear, readable animations that match the skill being performed.
- Forms and awakenings must visibly transform the correct hero and use that hero's own design.
- Keep effects visually distinct and avoid excessive screen clutter.
- Ensure cooldowns, damage, hit detection, and skill states work together correctly.
- Do not break existing combat behavior while adding new effects.

## 6. UI and Mobile Compatibility
- Keep the interface usable on mobile screens and touch controls.
- Check portrait layouts and prevent overlapping, clipped, or stretched elements.
- Make buttons large enough to tap and ensure every visible button works.
- Preserve the existing visual style unless a redesign is requested.
- Test on small mobile viewports, including an Honor X7a-sized screen.

## 7. Compatibility and Performance
- Preserve the project's existing runtime and file structure.
- Do not add external libraries, CDNs, or network requirements unless explicitly requested.
- Avoid unnecessary heavy effects, repeated timers, memory leaks, and expensive animation loops.
- Keep the game usable offline if the current implementation supports offline play.

## 8. Testing Before Finishing
- Check for JavaScript syntax errors and missing references.
- Test the affected feature and the systems connected to it.
- Check menus, navigation, combat, hero selection, skills, forms, and save behavior when relevant.
- Verify that unrelated existing features still work.
- Do not claim something is tested if it was not actually tested.

## 9. Update Discipline
- Implement only what was requested.
- Do not sneak in unrelated changes or extra systems.
- Do not remove behavior to make a new feature easier to implement.
- If a requested change risks damaging existing work, explain the risk before proceeding.
- At the end, report the exact files changed, what was added, and what was tested.

**Main game file currently present:** `play-2-3-2-2.html`

**Golden rule:** Read first, protect existing work, avoid duplicates, make original content, and test before finishing.
