You can add entirely new advancement frames, including custom colors, via data pack (or included in your mod).

You can specify additional frames, or edit existing ones, by placing json files in the directory: `assets/<data_pack_or_mod_name>/advancement_frame_types`. Vanilla frames cannot be overridden, though the ones [shipped with Paginated Advancements](https://github.com/DaFuqs/PaginatedAdvancements/blob/master/src/main/resources/assets/paginatedadvancements/advancement_frame_types/builtin.json) can.

# Properties:
* `texture_sheet`: The path to a texture file containing your custom advancement frame textures. Each frame has a size of 26x26 pixels and comes in a obtained & unobtained variant, placed directly on top of another. ([Reference](https://github.com/DaFuqs/PaginatedAdvancements/blob/master/src/main/resources/assets/paginatedadvancements/textures/gui/frames.png))
* `frames`: A list of frame entries, each containing:
  * `name`: The name of your frame. Combined with your data packs id / mod id, this will make up this frames identifier
  * `x`: The start x position of the frame in your texture sheet
  * `y`: The start y position of the frame in your texture sheet
  * `item_offset_x` (optional): Moves the advancements item that much to the right (or left, if negative)
  * `item_offset_y` (optional): Moves the advancements item that much down (or up, if negative)
  * `formatting` (optional): The text color used for advancements with your custom frame (possible values: `black`, `dark_blue`, `dark_green`, `dark_aqua`, `dark_red`, `dark_purple`, `gold`, `gray`, `dark_gray`, `blue`, `green`, `aqua`, `red`, `light_purple`, `yellow`, `white`)

# Example: Some builtin additional frames
Since the frames are registered within Paginated Advancements itself, the frames identifiers will result in `paginatedadvancements:arrow` and `paginatedadvancements:squircle`

```json
{
  "texture_sheet": "textures/gui/frames.png",
  "frames": [
    {
      "name": "arrow",
      "x": 0,
      "y": 0,
      "item_offset_x": -4,
      "item_offset_y": 0,
      "formatting": "yellow"
    },
    {
      "name": "squircle",
      "x": 26,
      "y": 0,
      "formatting": "gray"
    }
  ]
}
```