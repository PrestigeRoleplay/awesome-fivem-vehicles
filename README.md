# Awesome FiveM Vehicles [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of tools, resources, and guides for working with vehicles on FiveM servers.

## Contents

- [Tools](#tools)
- [Browser Tools (FiveMRides Studio)](#browser-tools-fivemrides-studio)
- [Reference](#reference)
- [GTA V Enhanced (gen9)](#gta-v-enhanced-gen9)
- [Engine Sound Packs](#engine-sound-packs)
- [Guides & Tutorials](#guides--tutorials)
- [Vehicle Sources](#vehicle-sources)
- [Frameworks & Scripts](#frameworks--scripts)
- [Performance Tips](#performance-tips)
- [File Format Reference](#file-format-reference)

---

## Tools

- [FiveMRides Vehicle Converter](https://fivemrides.com/converter/) - Convert a GTA5-Mods vehicle to a FiveM resource: meta files, engine sound, handling preset and fxmanifest generated for you.
- [FiveMRides Resource Optimizer](https://fivemrides.com/optimizer/) - Reduce vehicle texture and model sizes with BC5/BC7 compression and polygon decimation. Keep your original and test the result in game.
- [fivem-vehicle-validator](https://github.com/PrestigeRoleplay/fivem-vehicle-validator) - CLI tool to validate FiveM vehicle resources for missing files, bad references, and common mistakes.
- [fivem-joaat-hash](https://github.com/PrestigeRoleplay/fivem-joaat-hash) - JOAAT hash calculator for FiveM vehicle model names and other identifiers.
- [fivem-handling-presets](https://github.com/PrestigeRoleplay/fivem-handling-presets) - Ten handling presets (street, drift, racing, off-road, muscle and more) with a CLI that applies them to a handling.meta.
- [fivem-vehicle-template](https://github.com/PrestigeRoleplay/fivem-vehicle-template) - Starter FiveM vehicle resource with documented fxmanifest, vehicles, handling, carcols and carvariations metas.
- [ToolKitV](https://github.com/UmbrellaRE/ToolKitV) - Texture optimizer for GTA V/FiveM resources. Texture-only; does not support 3D model optimization.
- [OpenIV](https://openiv.com/) - The essential GTA V file editor for browsing and extracting game archives (RPF), textures, and models.
- [CodeWalker](https://github.com/dexyfex/CodeWalker) - 3D map and model viewer for GTA V. Useful for inspecting YFT/YDR models and YTD textures.
- [YTD Texture Memory Calculator](https://nilo3d.com/tools/ytd-texture-size/) - Free browser tool that shows the streaming memory of each texture in a .ytd before the server prints the oversized asset warning. No upload.

## GTA V Enhanced (gen9)

FiveM for GTA V Enhanced runs as a separate client (early access since July 2026). Legacy YFT/YTD assets do not load on it - every vehicle must be converted, and a clean conversion is not proof it works in game.

- [FiveM on GTA V Enhanced: Install and Run Custom Vehicles](https://fivemrides.com/fivem-enhanced-vehicles-guide/) - Full field guide: Alchemist refine + convert pipeline, Enhanced FXServer setup, and the common failure signatures (streaming timeouts, client crashes, silent engines).
- [FiveM Enhanced Cars overview](https://fivemrides.com/fivem-enhanced-cars/) - What the gen9 client changes for vehicle mods and how in-game verification works.
- [Alchemist](https://docs.fivem.net/) - Official Cfx.re Legacy-to-Enhanced asset conversion tool. Always run `--refine` before the convert pass; a straight convert can produce files that crash the Enhanced client despite valid headers.
- **DLC audio bank trap** - On the Enhanced client, DLC vehicle sound banks (`kanjo`, `nero`, `xa21`, `jugular`, `trophytruck`, `schafter3`, `minivan2`, `elegy`...) play no engine sound, while base-game banks (`adder`, `baller`, `infernus`, `sandking`...) work. Remap `<audioNameHash>` to a base-game bank of the same class (e.g. `elegy` to `elegy2`, `schafter3` to `schafter2`).
- **Edition check** - `curl http://<ip>:30120/info.json` returns `"gamename": "gta5enhanced"` on an Enhanced server, `"gta5"` on Legacy.

## Browser Tools (FiveMRides Studio)

Free to open and preview; exports and processing are paid with credits, and each tool shows its quote before a job is confirmed. Hub: [fivemrides.com/studio](https://fivemrides.com/studio/).

- [FiveM Vehicle Studio](https://fivemrides.com/debadger/) - Beta 3D editor that removes badges from a FiveM car and can add emergency lights, rims, seats and more, returning one ready-to-stream resource.
- [Livery Studio](https://fivemrides.com/livery-studio/) - Make a car livery-ready, including cars with no livery slot, and paint it in 3D.
- [Carpack Builder](https://fivemrides.com/carpack-builder/) - Merge up to 50 vehicle resources into one pack with unique modkit IDs and correct data_file order.
- [Soundpack Maker](https://fivemrides.com/soundpack-maker/) - Apply a recorded engine sound to a car through audioNameHash, with free previews.
- [Weapon Studio](https://fivemrides.com/weapon-studio/) - Repaint GTA V weapons in 3D and download a ready FiveM resource.
- [Tattoo Studio](https://fivemrides.com/tattoo-studio/) - Put custom tattoo designs on the freemode peds and export an add-on tattoo resource.
- [Clothing Studio](https://fivemrides.com/clothing-studio/) - Turn a GTA clothing pack into a checked FiveM add-on clothing resource.
- [Map Merger](https://fivemrides.com/map-merger/), [Map Fixer](https://fivemrides.com/map-fixer/) and [Map Optimizer](https://fivemrides.com/map-optimizer/) - Merge, repair and lighten MLO and ymap resources, with a free inspection first.

## Reference

- [FiveM Car Spawn Codes](https://fivemrides.com/fivem-spawn-codes/) - Searchable list of all 218 vanilla GTA 5 vehicle spawn codes by class, plus a JOAAT hash calculator.
- [GTA 5 Vehicles Database](https://fivemrides.com/gta-5-vehicles/) - One page per vanilla vehicle with spawn code, JOAAT hash, handling.meta numbers and audioNameHash.
- [FiveM Glossary](https://fivemrides.com/fivem-glossary/) - Plain-English definitions: add-on vs replace, modkit, LOD, YTD, YFT, fxmanifest and more.
- [FiveMRides Community](https://fivemrides.com/community/) - Free gallery of weapon skins, liveries, plates and textures made by members.
- [fivem-spawn-codes](https://github.com/nilo3ddev/fivem-spawn-codes) - Spawn codes of every GTA V vehicle, weapon and ped as CSV and JSON, for scripts and spreadsheets (MIT).

## Engine Sound Packs

- [SpiritsCreations FiveM-Engine-Sound-Pack](https://github.com/SpiritsCreations/FiveM-Engine-Sound-Pack) - Open-source collection of engine sound files ready for FiveM integration.
- V8 muscle car sound packs - popular on GTA5-Mods.com, realistic idle and rev samples.
- JDM/tuner engine sounds - turbocharged inline-4 and boxer engine audio replacements.
- European supercar sound packs - high-RPM V10/V12 exhaust and intake sounds.
- Diesel truck engine sounds - deep-tone diesel idle and acceleration audio.
- Electric vehicle sound mods - EV whine and regenerative braking audio for Tesla-style builds.

## Guides & Tutorials

- [How to Install Custom Cars on FiveM](https://fivemrides.com/how-to-install-fivem-cars/) - Step-by-step guide covering resource setup, fxmanifest, and server.cfg.
- [How to Fix Texture Loss on FiveM](https://fivemrides.com/fivem-texture-loss-fix/) - Diagnose and fix texture streaming issues on your server.
- [FiveM Vehicle Optimization Guide](https://fivemrides.com/fivem-vehicle-optimization/) - Best practices for reducing file sizes and improving client performance.
- [Debadged vs Lore Friendly Vehicles](https://fivemrides.com/fivem-debadged-vs-lore-friendly/) - Understand the difference and when to use each type.
- [Best FiveM Cars 2026](https://fivemrides.com/best-fivem-cars/) - Curated picks for the best vehicle mods this year.
- [FiveM Car Not Spawning - 9 Causes & Fixes](https://fivemrides.com/fivem-car-not-spawning/) - Diagnostic checklist for the tanker/trailer bug, invalid model errors, and streaming failures.
- [FiveM Resmon High Fix](https://fivemrides.com/fivem-resmon-high-fix/) - Find and fix the scripts inflating your resource monitor times.
- [FiveM Vehicle LOD Fix](https://fivemrides.com/fivem-vehicle-lod-fix/) - Stop vehicles from disappearing at distance with proper lodDistances tuning.
- [FiveM Car Spawns as Tanker or Trailer](https://fivemrides.com/fivem-car-spawns-as-tanker/) - Why a custom car spawns as a tanker or trailer: the model failed to stream, with 6 causes to check.
- [FiveM Addon Cars: Add-On vs Replace](https://fivemrides.com/fivem-addon-cars/) - What each method changes and when to use it.
- [How to Add a Livery to Any FiveM Car](https://fivemrides.com/guides/fivem-car-livery/) - How GTA liveries work (sign textures, vehicle_paint3, UV channel 2, carvariations), by hand or with a 3D tool.
- [How to Add Seats to a FiveM Car](https://fivemrides.com/guides/add-seats-to-fivem-car/) - Seat bones, vehiclelayouts.meta and numSeatsOverride.
- [How to Add a Tow Hitch to a FiveM Car](https://fivemrides.com/guides/add-tow-hitch-fivem-car/) - The attach_female tow point and vehicles.meta trailers.
- [How to Add a Body Kit to a FiveM Add-On Car](https://fivemrides.com/guides/fivem-add-body-kit-to-add-on-car/) - Widebody, flares, skirts and lip without Blender.
- [FiveM Car Lights Explained](https://fivemrides.com/guides/fivem-car-lights-vehicle-lightsemissive-ids/) - The vehicle_lightsemissive shader and the light IDs for brake, reverse, indicators and headlights.
- [FiveM Brake Calipers and Big Brake Kit](https://fivemrides.com/guides/fivem-brake-calipers-big-brake-kit/) - Change caliper color or fit a big brake kit that stays still while the wheel spins.
- [GTA 5 Trailers and Attach Points](https://fivemrides.com/guides/gta-5-trailers-attach-points-vehicles-meta/) - How trailers attach through vehicles.meta.
- [FiveM Car Showcase Video](https://fivemrides.com/guides/fivem-car-showcase-video-360-gif/) - Make a 360 degree MP4 or GIF of your car for Discord.
- [Best Free FiveM Cars 2026](https://fivemrides.com/best-free-fivem-cars/) - Free car releases and packs with original creator links and installation checks.
- [Cfx.re Documentation](https://docs.fivem.net/) - Official FiveM documentation covering natives, resource manifests, and server configuration.

## Vehicle Sources

- [FiveMRides Shop](https://fivemrides.com/) - Ready-made FiveM cars: debadged vehicles, car packs, bulletproof and emergency units.
- [GTA5-Mods.com](https://www.gta5-mods.com/) - The largest GTA V modding community. Many vehicle mods can be converted for FiveM use.
- [5Mods](https://www.gta5-mods.com/vehicles) - Dedicated vehicles section with filters for car, truck, bike, and emergency categories.
- [Cfx.re Forums](https://forum.cfx.re/) - Official FiveM community forums with a releases section for free vehicle resources.

## Frameworks & Scripts

### Frameworks

- [ESX Core](https://github.com/esx-framework/esx_core) - The most widely used FiveM roleplay framework. Built-in garage and vehicle ownership systems.
- [QBCore](https://github.com/qbcore-fivem/qb-core) - Modern RP framework with robust vehicle management, garages, and mechanic job support.
- [ox_lib](https://github.com/overextended/ox_lib) - Utility library used across both ESX and QBCore for UI elements, callbacks, and shared functions.

### Vehicle Scripts

- [qb-garages](https://github.com/qbcore-fivem/qb-garages) - Garage system for QBCore with impound lot and multi-location support.

## Performance Tips

- **16 MB YTD streaming limit** - FiveM cannot stream texture dictionaries larger than 16 MB. Split oversized YTDs or compress textures to stay under the limit.
- **Server convars for texture quality** - Use `str_maxVehicleTextureRes` (default 1024) and `str_maxVehicleTextureResRgba` (default 512) to cap client-side texture resolution and prevent VRAM spikes.
- **LOD management** - Ensure your vehicles include proper LOD levels (high, med, low). Missing LODs force the client to render the high-detail model at all distances.
- **Texture compression matters** - Use BC5 for normal maps, BC7 for specular maps, and DXT1/DXT5 for diffuse. This is what the [FiveMRides Optimizer](https://fivemrides.com/optimizer/) does automatically.
- **Polygon count targets** - Aim for under 50k triangles for the high LOD. Anything above 80k will cause noticeable frame drops in populated areas.
- **Test with multiple vehicles** - A single vehicle may run fine, but performance problems appear when 10+ custom vehicles are in view simultaneously.
- **Read the full guides** - [FiveM Vehicle Optimization Guide](https://fivemrides.com/fivem-vehicle-optimization/) and [Texture Loss Fix](https://fivemrides.com/fivem-texture-loss-fix/) cover these topics in depth.

## File Format Reference

| Format | Extension | Description |
|--------|-----------|-------------|
| **YTD** | `.ytd` | Texture dictionary. Contains all textures (diffuse, normal, specular) for a vehicle in DDS format inside a RAGE container. |
| **YFT** | `.yft` | Fragment type (model). The main 3D model file for vehicles, including physics, breakable parts, and LODs. |
| **YDR** | `.ydr` | Drawable model. Static 3D models used for props, wheels, and non-fragmented objects. |
| **handling.meta** | `.meta` | Vehicle physics and handling data - mass, acceleration, braking, suspension, traction. |
| **vehicles.meta** | `.meta` | Vehicle definition - model name, make, type, class, dashboard type, wheel type, and flags. |
| **carvariations.meta** | `.meta` | Paint colors, liveries, extras, and modification kits available for the vehicle. |
| **fxmanifest.lua** | `.lua` | FiveM resource manifest. Declares all files the resource contains so the server knows what to stream to clients. |

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding resources to this list.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the authors have waived all copyright and related or neighboring rights to this work. See [LICENSE](LICENSE) for details.
