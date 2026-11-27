# Physics Dropper 2 Lite

Drop objects with realtime physics, right in the Blender viewport. Free.

![2,000 cubes dropped live in the viewport](media/drop.webp)

Select objects, press **V**, and they fall, collide and settle while you watch. **Done** (Shift+V) keeps the result, **Cancel** puts everything back. There is nothing to bake.

Physics Dropper 2 is a rewrite of [Physics Dropper](https://github.com/Ladypoly/physics_dropper) on the [Jolt Physics](https://github.com/jrouwe/JoltPhysics) engine.

## Download

**[Latest release](../../releases/latest)**. Pick the zip for your system:

| System | File |
|---|---|
| Windows x64 | `physics_dropper2_lite-2.0.0-windows_x64.zip` |
| Linux x64 | `physics_dropper2_lite-2.0.0-linux_x64.zip` |
| macOS, Apple Silicon | `physics_dropper2_lite-2.0.0-macos_arm64.zip` |

Install: drag the zip into Blender, or **Edit → Preferences → Get Extensions → ⌄ → Install from Disk**. The panel is in the 3D View sidebar (N), **PhyDrop 2** tab.

Requires Blender 5.1 – 5.3. Windows and Linux need a CPU with AVX2; macOS needs 13 or newer. Intel Macs and ARM Windows/Linux are not supported.

## What's in Lite

- **Drop** (V) and **Done** (Shift+V)
- **Shake**: settles a pile so things slip into gaps
- **Freeze**, and **Start Frozen**: things wait in the air until something touches them
- **Cloth**: drapes over dropped objects, presets from Silk to Rubber, live settings
- **Record Keyframes**: the drop becomes keyframes
- **Collide With** Nearby, a Collection, or All; Collision Proxies; Hollow shapes for bowls and crates

## The full version

Adds the **Physics Brush** (Drag with axis locks, Pull, Push, Explode, Pin), **Paint / Drop / Shoot** assets from a collection, **ragdolls** from any armature with live stiffness, and live scene gravity.

**[Physics Dropper 2 on Superhive](https://superhivemarket.com/products/physics-dropper-2)**. Installing it switches Lite off automatically, and your files work in both.

## Problems and ideas

Please [open an issue](../../issues). Include your system, Blender version and what you did; a small .blend helps a lot. I test mostly on Windows, so Linux and macOS reports are especially welcome.

## License

GPL-3.0-or-later. Includes the Jolt Physics engine through [Culverin](https://github.com/Ladypoly/Culverin) (MIT, see `licenses/` in the zip).
