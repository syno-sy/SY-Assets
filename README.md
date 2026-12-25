# SY_Assets

Phone props for SY_SmartPhone: an iPhone-style phone in 9 colours (`sy_phone` and the 8 case colours), with the
phone's real home screen on the screen. `server.cfg` starts it before the phone:

```
ensure SY_Assets
ensure SY_SmartPhone
```

## Rebuilding the phones

You need [Blender](https://www.blender.org/download/) 4.2 or newer and the
[Sollumz](https://github.com/Sollumz/Sollumz/releases) add-on, with its optional native export dependency
(Edit → Preferences → Add-ons → Sollumz).

1. Optional: capture the home screen again after you change the phone UI. Start the web dev server
   (`pnpm dev` in `SY_SmartPhone/web`), then run:

   ```powershell
   node "D:\FivemServer\esx-server\server-data\resources\SY_Assets\source\capture_screen.mjs"
   ```

2. Build and export. This writes the 9 `.ydr` files and `sy_phones.ytyp` into `stream/`:

   ```powershell
   & "C:\Program Files\Blender Foundation\Blender 5.3\blender.exe" --background --python "D:\FivemServer\esx-server\server-data\resources\SY_Assets\source\build_phones.py" -- --export
   ```

   Leave out `--background` and `-- --export` to open the phones in Blender and look at them instead.

3. Restart the server, or run `ensure SY_Assets` then `ensure SY_SmartPhone`.

4. Optional: render the inventory pictures (256x256 PNGs in `source/inventory/`, named after the items in
   `Config.PhoneCases.items`), then copy them to your inventory's image folder (`esx_inventory/web/images`,
   `ox_inventory/web/images`, …):

   ```powershell
   & "C:\Program Files\Blender Foundation\Blender 5.3\blender.exe" --background "D:\FivemServer\esx-server\server-data\resources\SY_Assets\source\sy_phones.blend" --python "D:\FivemServer\esx-server\server-data\resources\SY_Assets\source\render_icons.py"
   ```

To change the size, colours or screen, edit the top of `source/build_phones.py` and run step 2 again.

## Files

- `source/build_phones.py`: builds the phones, their DXT1 `.dds` textures and the model list, and exports them.
- `source/render_icons.py`: renders the inventory pictures into `source/inventory/`.
- `source/capture_screen.mjs`: saves the home screen as `source/textures/sy_home.png`. Without it the screen
  gets a plain gradient.
- `source/sy_phones.blend`, `source/textures/`, `source/sy_phones.ytyp.xml`: written by the build, for looking at.

## In game

- If the phone sits wrong in the hand, change `offset` and `rotation` in `Config.PhoneProps`
  (SY_SmartPhone `config/Config.lua`). They only apply to the SY models.
- Case colours only apply when `Config.PhoneCases.enable` is on. Otherwise everyone gets `sy_phone`.
- A colour with no model falls back to `sy_phone`, then to the GTA phone.
