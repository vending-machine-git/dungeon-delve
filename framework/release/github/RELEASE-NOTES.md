# Dungeon Delve 0.20.5 - Full Windows Release (December 2)

The complete current Dungeon Delve package for private 2-4 player Barony games.
This release supersedes all earlier downloads and includes every shipped update.

- **Fixed:** almost all menu and in-game text disappeared from December 1. Barony
  turns on its holiday theme in December, and the mod loaded that theme's small
  partial language file instead of the full one. The launcher now loads Barony's
  full language files first, with the holiday additions on top.
  The runtime, content, gameplay and protocol are unchanged from `v0.20.5-full.1`.
- Merchant stock, buyback and sale items show full native item tooltips with
  effects, rarity and exact rolls, alongside the usual prices and trading controls.
- Used hatches and portals disappear for everyone, including their lights and
  minimap markers. Other players must find an unused exit.
- Spell preparation takes twice vanilla time before equipment/spellbook speed
  bonuses. Normal campaigns and overcharge-repeat behavior retain native rules.
- Includes the latest monster rosters and disabled monster infighting, furnished
  merchant kiosks, reward rooms/chest vaults, gates, remastered narration, Steam
  invites/relay and Direct IP support.

Download **Dungeon-Delve-0.20.5-Setup.exe** (recommended) or the complete
**Dungeon-Delve-0.20.5-windows-x64.zip**. Verify it against **SHA256SUMS.txt**.
Setup detects your Barony directory; alternatively extract the ZIP directly
into the folder containing **barony.exe**. Open **Dungeon Delve.exe** beside it.
No earlier mod release or Workshop subscription is required.

**Updating:** close Dungeon Delve on every PC. Rename an existing
**Dungeon-Delve-0.20.5** supporting folder before installing/extracting this
complete package. Updating only the launcher will not update gameplay.
All peers need this December 2 full release (`v0.20.5-full.2`), including players
who already have the older 0.20.5. Runtime/content 0.20.5, protocol 35, API 1;
distribution revision **full-windows-20261202-1**.

Requires an owned compatible Steam Windows Barony 5.0.2 installation and Windows
x64. The launcher copies verified DLLs from your own game. Retail files, personal
saves and configuration are preserved; game assets/DLLs are not distributed.
Everyone must have Dungeon Delve open before accepting a Steam invite. Two real
Steam accounts and WAN/human balance acceptance remain unverified.

Validated production runtime: `6b16284211284040c306b5ace4f2c33164c55ec7713008e007697b984b13f667`.
Native merchant, spell-timing, normal-campaign scope and all three four-player
battle cases pass. Installer, launcher and package checks pass.
Source is available in the repository; GitHub's automatic source archives are
not the playable download. Unofficial; not affiliated with Turning Wheel.
