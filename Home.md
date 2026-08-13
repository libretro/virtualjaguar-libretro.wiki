Welcome to the virtualjaguar-libretro wiki.

This wiki is intentionally thin — the canonical, maintained references live elsewhere:

- **Project site** (features, enhancement evidence, compatibility matrices): https://jaguar.provenance-emu.com/
- **Core documentation** (options, BIOS, controllers): https://docs.libretro.com/library/virtual_jaguar/
- **Release notes**: https://github.com/libretro/virtualjaguar-libretro/tree/master/docs
- **Bug reports**: https://github.com/libretro/virtualjaguar-libretro/issues

## ROM patches

Softpatching (IPS and friends, applied by the frontend) works for **cartridge** content since v3.3.0. Jaguar CD images are loaded by path and are not softpatched. The how-to and the curated known-patch catalogue (with target dump CRCs) live in-repo: [docs/rom-patches.md](https://github.com/libretro/virtualjaguar-libretro/blob/master/docs/rom-patches.md).
