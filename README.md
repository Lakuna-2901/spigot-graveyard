# spigot-graveyard
Yet another spigot plugin that adds graves
## Commands
 * gtp - Teleports you to a grave(a death info card is required). Usage: `/gtp` holding a death info card.
 * keepinventory - Per-player one time keepinventory. Usage: `/keepinventory <player>` or (in-game only) `/keepinventory`
 * giveexpvoucher - Give you a piece of paper that is a EXP voucher. Usage: `/giveexpvoucher <amount>`
 * removeinfos - Removes death info cards from your inventory. Usage: `/removeinfos`
 * opengrave - Removes the lock from a grave. Usage: `/opengrave` or (admin-only) `/opengrave --force` (looking at a grave)
 * soulbind - Adds the soulbound "tag" onto the held item. Usage: `/soulbind` or to remove `/soulbind -r`

## Config.yml
See `config_with_descriptions.yml`.

---

## Revival port — Paper 1.21.1

This repository is an unofficial revival fork of [Mm2PL/spigot-graveyard](https://github.com/Mm2PL/spigot-graveyard). The original project is no longer maintained for current servers, so it has been ported to **Paper 1.21.1** (Java 21). All credit for the original plugin goes to its original author(s). The original license and copyright notices are preserved unchanged — see `LICENSE` in this repository (license: GPL-3.0).

Current port version: **1.2-lakuna.1** — see [CHANGELOG.md](CHANGELOG.md) for the port's change history.

What changed in the port:
- Maven build added (original Eclipse/Ant layout kept); Paper API 1.21.1; Java 21. The original Java code is unchanged.
