# Changelog

## [2.4.5] SERVER - 2026-11-15

- Lost Cities no longer builds stairs between streets on different levels. Only newly generated chunks change.
- Updated Better Compatibility Checker, the server list version and the server icon to 2.4.5.

## [2.4.5] CLIENT - 2026-11-15

- Lost Cities no longer builds stairs between streets on different levels. Only newly generated chunks change.
- Added Shaders Companion 0.9.3, which comes with ABZA Shader 1.0.30 (installed as "ABZA Shader") and lets it show what's off screen in water and glass reflections.
- Removed the separate ABZA Shader 1.0.2 download and its custom settings, so the shader now comes from Shaders Companion with its default settings.
- No shader pack is turned on by default. Pick one in the shader menu if you want it.
- Updated the modpack manifest, Better Compatibility Checker, title screen and profile image to version 2.4.5.

## [2.2.4] SERVER - 2026-11-06

- Rebalanced Improved Mobs: difficulty doesn't rise for the first 3 in-game days, mob weapons and armor unlock by difficulty instead of appearing at random from day 1, difficulty stops at 150, and health, damage, speed and other stat boosts have lower caps.
- Mob-thrown TNT no longer breaks blocks, and the Superb Warfare Beast can no longer spawn on mobs.
- Fixed the Improved Mobs breaking tools, which listed a misspelled diamond axe and shovel.
- Replaced the Puffish Skills tree. The 2.2.2 tree referenced content that isn't in the pack, so the skill tree didn't load at all.
- Days survived now count each player's own time online instead of server uptime, so restarts no longer lose progress toward the 100 days quests.
- Ore vein layouts no longer reshuffle on every restart.
- Milk can no longer be drunk, since it cured infection without a golden apple.
- Added Scalpel and moved the hidden item list from CraftTweaker to Scalpel rules.
- Removed JEITweaker, which nothing uses now that Scalpel hides items.
- Removed a gamerule command for a mod that isn't in the pack.
- Disabled the CustomNPCs update checker and Distant Horizons memory warnings, matching the client.
- The HUD day now follows the world's day, including nights skipped by sleeping, so it matches the 3-day grace period.
- Lowered the Undead Revamp 2 Bomber's explosion damage from 1000 to 12.
- Skill XP now only comes from damaging hostile mobs, so farm animals and other players can't be farmed for it.
- Fixed the Better Compatibility Checker modpack name and updated its version to 2.2.4.
- The server list now shows the pack name and version.
- Pinned the server starter jar to 0.1.35, so a new upstream release can't change the server without warning.
- Updated the server icon with the new version.

## [2.2.4] CLIENT - 2026-11-06

- Rebalanced Improved Mobs: difficulty doesn't rise for the first 3 in-game days, mob weapons and armor unlock by difficulty instead of appearing at random from day 1, difficulty stops at 150, and health, damage, speed and other stat boosts have lower caps.
- Mob-thrown TNT no longer breaks blocks, and the Superb Warfare Beast can no longer spawn on mobs.
- Replaced the Puffish Skills tree, which didn't load in 2.2.2 and 2.2.3.
- Days survived now count each player's own time online, ore vein layouts no longer reshuffle on restart, and milk can no longer be drunk to cure infection.
- The HUD day now follows the world's day, including nights skipped by sleeping, so it matches the 3-day grace period.
- Lowered the Undead Revamp 2 Bomber's explosion damage from 1000 to 12.
- Skill XP now only comes from damaging hostile mobs.
- Added Scalpel and moved the hidden item list from CraftTweaker to Scalpel rules.
- Removed JEITweaker, which nothing uses now that Scalpel hides items.
- Fixed a typo in the vaccine tooltip and the Better Compatibility Checker modpack name.
- Updated the modpack manifest, Better Compatibility Checker and title screen to version 2.2.4.
- Replaced the profile image with an animated icon showing the version.

## [2.2.3] SERVER - 2026-11-02

- Added a dedicated server pack with launch scripts, server properties, mod configurations, and KubeJS content.
- Removed disabled mod files and unused client-only configuration/assets from the server pack, including old FancyMenu, sound, and loading-screen files.
- Removed the Default Options mod configuration and obsolete server tips files.
- Updated the server's Better Compatibility Checker modpack version to 2.2.3.

## [2.2.3] CLIENT - 2026-11-02

- Updated the modpack manifest to version 2.2.3 and removed SuperMartijn642's Core Lib.
- Added Wabbanode Companion with custom branding and affiliate-link configuration.
- Disabled the CustomNPCs update checker and Distant Horizons low-memory and pooled-object warning messages.
- Updated the title-screen layout with a new banner image.
- Added ABZA Shader water-detection configuration.
- Updated the client's Better Compatibility Checker modpack version to 2.2.3.

## [2.2.2] - 2026-10-24

- Reworked the Puffish Skills category from `skilltree` to `tier_one`, updating its category data and configuration.
- Added and updated mod settings, including client and server defaults, sound profiles, and the title screen layout.
- Updated Distant Horizons settings to suppress compatibility and garbage-collector warnings, and added Better Compatibility Checker and ModernFix configuration.
- Removed deprecated shaderpack configuration files.
- Added the mod list page and profile image, and corrected the modpack name in the manifest.
- Cleaned up and reformatted several KubeJS scripts.
