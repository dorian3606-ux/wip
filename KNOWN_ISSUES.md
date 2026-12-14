# Known Issues

This file tracks release blockers and risky systems. Use GitHub issues for actionable work; keep deeper implementation notes in the local mod `tools/` folder.

## Active Risk Areas

- **Ammo migration:** Broad all-at-once ammo unification caused instability before rollback. Future ammo work should happen one weapon family at a time and use `tools/MOONIC_AMMO_FAMILY_MATRIX.md` as the rule sheet.
- **Mental/psyker ammo:** Keep `mental_staff.ammo` reserved for actual psyker staff weapons. If a transferable mental trait is added later, test one family first, e.g. `mhf_raider.mental.ammo`, before expanding.
- **Forcefields and shields:** Basic, elite, luck, War Pilgrim holy, and Juggernaut dark-red energy shields need spawn, damage, break, and recharge smoke tests.
- **Localization gaps:** New or renamed weapons, ammo, shields, helmets, and breed IDs need `desc/stuff`, `desc/weapon`, or `desc/ammo` coverage before upload.
- **Conquest validation (#6):** The roster and research trees have been rebuilt in the recorded balance pass. Verify live paths, purchases, representative deployments, save/reload/exit, and intentional placeholders on the current build; complete balance checks separately.
- **Compatibility and source folder (#1/#7):** Confirm the active Moonic directory and standalone backup. A base-game Conquest sample now uses `mods/template` (September 2026 update); overlap is possible, not a confirmed incident. Record installed game, Indomitus and Moonic versions before testing.
- **Trim safety:** Do not delete or move live assets until zero-reference proof is recorded in `tools/MOONIC_STEAM_UPLOAD_TRIM_AUDIT.md`.

## Recorded Stabilization (historical, not current runtime proof)

- Latest documented static sweep: 1,851 files checked, 89/89 Valkyrie references resolved and zero reported parser/structural or missing-reference errors in the checked categories.
- Recorded progress: reorganized MDF/MHF Conquest trees, Jackal progression, Maroon packages, Keres Storm assignments, Hectae support and Doris reference repairs. Live Editor and full Conquest tests are outstanding.

- The generated MDF/MHF `mental_staff` ammo overlay was rolled back and the game was reported working again.
- Local docs record a complete Moonic breed rebalance and exact baseline re-ladder across 302 breed files.
- `test/old/` is quarantine/reference content, not active gameplay content.
