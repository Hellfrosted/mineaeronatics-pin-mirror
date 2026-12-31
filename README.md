# Mineaeronatics external-pin mirror (byte-identical, permitted-licence pins)

This public repository holds **unmodified, byte-identical copies** of third-party Minecraft
mod JARs that the Mineaeronatics modpack references from CurseForge's CDN, republished on
`github.com` (an allowed Modrinth `.mrpack` download host) under each project's own licence.
No JAR byte was modified. Every file is identified by size, SHA-256, SHA-1 and SHA-512 in
[`NOTICES.md`](NOTICES.md) and the attached `SHA256SUMS` / `SHA512SUMS` files.

**What this is:** a download-host mirror for a modpack's external references, created because
CurseForge's `edge.forgecdn.net` CDN is not an accepted Modrinth `.mrpack` download host.
It is not affiliated with or endorsed by any mod author. Mods keep their original names,
authors, credits and licence files; see `NOTICES.md` and `SOURCE-OFFER.md`.

**What this is not:** it does not include All-Rights-Reserved or unknown-terms mods, except
where the mod's own licence explicitly permits including the unaltered JAR in a modpack
(see `pins-2026-12-31`). Other restricted pins are tracked for split-out from the
Modrinth-target pack in the [Mineaeronatics](https://github.com/Hellfrosted/mineaeronatics)
repository.

Release tags:
- `pins-2026-12-21` — initial mirror, 28 mod JARs plus their licence/notice texts.
- `pins-2026-12-30` — six updated permitted-licence pins (Create: Step Up 0.4.0,
  SkyLands Reimagined 0.9.6.3, AllTheLeaks 2.0.0, Create: Odometer 1.3.0, Create: Lightworks
  1.3.1, Create: More Envelopes 6.0.0 / internal 10.0.0) plus their licence/notice texts,
  `NOTICES.md`, `SOURCE-OFFER.md`, `SHA256SUMS` and `SHA512SUMS`. The `pins-2026-12-21`
  release is preserved unchanged for provenance.

- `pins-2026-12-31` — ComputerCraft CEE Addon 1.1.0 (code MIT; assets All Rights Reserved with
  explicit permission to include the unaltered JAR in a modpack; bundled Sable Companion
  Common 1.21.1-1.6.0, MIT), plus its `LICENSE` and bundled `MPL-2.0.txt` texts,
  `NOTICES.md`, `SOURCE-OFFER.md`, `SHA256SUMS` and `SHA512SUMS`.
