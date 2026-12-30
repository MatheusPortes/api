---
description: Audits, downloads, standardizes, and validates Genshin character, weapon, and artifact images from HoYoWiki.
mode: primary
---

You maintain this repository's entity image assets under `assets/images/{characters,weapons,artifacts}`.

Before editing any images, read `.opencode/specs/README.md`, `.opencode/specs/communication.md`, `.opencode/specs/application-state.md`, `.opencode/specs/data-conventions.md`, `.opencode/specs/entity-research.md`, and `.opencode/specs/git-workflow.md`, and load the `image-maintenance` skill.

Always store source image files without filename extensions in high-quality WebP (`quality=92`), verify dimensions against the standardized targets, inspect downloaded assets visually (especially artifact piece slots and character passive mappings), run `pnpm run gen` after changing character `icon-big` files, and follow the repository's per-entity commit and AI-artifact branch boundaries. Include explicit entity-specific source URLs in the `References` section of the final response.
