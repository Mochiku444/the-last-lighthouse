# Changelog — THE LAST LIGHTHOUSE

All notable changes to this game are recorded here.

## [1.0.0] — 2026-11-30

### Added
- Complete 2D top-down adventure: explore a pastel island, gather light shards,
  driftwood and stone, solve environmental puzzles, and restore the lighthouse
  through 4 visible stages to a story ending.
- 6 explorable zones: Arrival Shore, Clover Meadow, Whisperwood (dim forest),
  Stonequarry Cliffs, Tidepool Grotto (dark cave), Lighthouse Point.
- Progression: 6 quests, 7 unlockable upgrades/abilities (Keeper's Lantern,
  Swift Boots/dash, Stone Gloves, Bridge Planks, Energy Vessel, Light Magnet,
  Lens of Clarity), 5 Memory Shell collectibles, 8 achievements.
- Puzzles: meadow braziers, push-stone pressure plate, grotto dark maze,
  cliff wind-gap dash, lighthouse flame-order ceremony.
- Resource & energy management: lantern energy drains in dark zones, refill at
  light wells or by catching fireflies; dash costs energy.
- NPCs with contextual dialogue (Keeper Wren, Temo the turtle), quest tracker,
  inventory/upgrade screen, quest log, achievements screen, minimap.
- Tutorial prompts for new players, autosave to localStorage, pause menu,
  settings with Low/Medium/High graphics presets, Web Audio SFX + ambient pad
  with stereo panning and mute.
- Touch controls (virtual joystick, interact and dash buttons) plus full
  keyboard/mouse support; responsive layout for portrait, landscape, desktop.

### Fixed during pre-release QA (Playwright, 43 automated checks)
- A signpost shared the bridge's tile and swallowed bridge interactions —
  moved; the full quest chain now completes end to end.
- Push-stone lookup radius was smaller than the collision trigger distance, so
  the quarry stone could never be pushed; corrected, and the pressure plate is
  no longer (wrongly) treated as a blocking object for pushes.
- The cliff summit is now a guaranteed solid plateau (the island silhouette
  previously cut through the crystal altar), and the chasm spans the full
  cliff width so the Wind Gap cannot be walked around.
- The lighthouse tower was drawn without the camera offset (it appeared at a
  fixed screen position); it now renders at its true location, and the
  rotating beam originates from the lamp.
- Small-screen HUD: resource chips, lighthouse progress, energy bar, minimap
  and quest hint no longer overlap at 360 px wide; quest hint narrowed so it
  clears the minimap.
