# Steam Release Checklist

Use this as the command checklist before building a Steam upload candidate. The local mod is the source of truth; the previously recorded folder was `D:\SteamLibrary\steamapps\common\Call to Arms - Gates of Hell\mods\template`. Confirm the actual path and backup as part of preflight. See [release tracker #1](https://github.com/dorian3606-ux/wip/issues/1) for time-boxed QA sessions.

## Preflight

- [ ] Confirm active Moonic directory and separate verified backup; distinguish it from the new base-game `mods/template` sample before any Steam repair or migration.
- [ ] Record game/build, Indomitus version/load order, and Moonic revision/date. Test only that combination.
- [ ] Confirm `mod.info` name, description, tags, and game version support are correct.
- [ ] Confirm the identified Moonic folder boots with the intended dependency stack.
- [ ] Confirm no full `resource/` or binary asset tree is being uploaded to this GitHub repo.
- [ ] Confirm `test/old/` remains quarantine/reference content and does not contain live required assets.

## Crash And Boot Checks

- [ ] Boot editor with the mod enabled.
- [ ] Check latest game/editor logs after boot.
- [ ] Spawn-test representative Moonic MDF and MHF units.
- [ ] Record any new crash signature in `KNOWN_ISSUES.md` and as a GitHub issue.

## Gameplay Data Validation

Historical result: 1,851 files statically checked with no reported structural/parser or missing-reference errors in the checked categories; 89/89 Valkyrie references resolved. Recheck the present revision. No live pass is inferred.

- [ ] Run brace checks on edited `.set`, `.inc`, `.ammo`, `.weapon`, `.def`, and `.mdl` text files.
- [ ] Validate breed inventories: filled weapon, matching ammo, valid special/ID items.
- [ ] Validate weapon/ammo references against `tools/MOONIC_AMMO_FAMILY_MATRIX.md`.
- [ ] Validate forcefields/shields: basic, elite, luck, holy, and Juggernaut dark-red shield.
- [ ] Validate localization coverage for new item, ammo, weapon, and breed IDs.

## Conquest Validation (#6)

The old blank-tree assumption is superseded by recorded MDF/MHF roster and progression work.

- [ ] Confirm current research/purchase data has no unintended placeholders or stale references.
- [ ] Run a fresh MDF Conquest smoke session: research, purchase, deploy, save/reload/exit.
- [ ] Run a fresh MHF Conquest smoke session: representative progression, vehicles, repaired Doris aircraft and Hectae support as applicable; save/reload/exit.
- [ ] Record tested IDs, map, revision, expected/actual result and log excerpt (PASS/FAIL/NOT TESTED/BLOCKED).
- [ ] Complete controlled balance checks and sufficient campaign testing before final release; smoke tests alone do not establish full balance.

## Release Content Checks

- [ ] Review `tools/MOONIC_STEAM_UPLOAD_TRIM_AUDIT.md` before moving or deleting anything.
- [ ] Confirm confirmed-keep assets still resolve in game.
- [ ] Confirm candidate-trim assets have zero-reference proof before quarantine.
- [ ] Confirm all remaining Conquest shells/placeholders are intentional, parser-safe and not hiding required content.

## Final Candidate

- [ ] Editor boot and fresh MDF/MHF Conquest checks succeed on the final candidate after all relevant changes.
- [ ] Smoke tests pass for one baseline, specialist, leader, elite/signature role per major regiment group.
- [ ] Update `CHANGELOG.md` with final release notes.
- [ ] Record final known issues and workarounds.
- [ ] Set Workshop compatibility tag only for the tested game version.
