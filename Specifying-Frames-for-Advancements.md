You can add entirely new advancement frames, including custom colors, via data pack (or included in your mod).

You can specify additional resonance drops, or edit existing ones, by placing json files in the directory: `assets/<data_pack_or_mod_name>/advancement_frames`. It contains a list of elements with these properties:

# Properties:
* `advancement`: The identifier of an advancement
* `frame`: The identifier of a frame, either a vanilla frame (`minecraft:task`, `minecraft:goal` or `minecraft:challenge`), [one shipped with Paginated Advancements](https://github.com/DaFuqs/PaginatedAdvancements/blob/master/src/main/resources/assets/paginatedadvancements/advancement_frame_types/builtin.json) (like `paginatedadvancements:arrow`), or [your own entirely](https://github.com/DaFuqs/PaginatedAdvancements/wiki/Adding-Advancement-Frames)

<details>
  <summary>Builtin Frame Overview</summary>
  
  ## Vanilla
| task | goal | challenge |
|------|------|-----------|
|![image](https://user-images.githubusercontent.com/26429514/229501363-e457d0df-c97d-4e50-9b15-7a70ee285610.png)|![image](https://user-images.githubusercontent.com/26429514/229501435-c8adaa99-c760-4aaa-9a38-7a377eb82059.png)|![image](https://user-images.githubusercontent.com/26429514/229501469-f42f66f0-458e-430e-b9e8-8ebb10c49719.png)|

  ## Shipped with Paginated Advancements
| arrow  | squircle  | star | butterfly | crested       | corners | heart |
|--------|-----------|------|-----------|---------------|---------|-------|
|![image](https://user-images.githubusercontent.com/26429514/229500486-d672895d-0b6a-4ca9-8eb5-6f84f90b926f.png)|![image](https://user-images.githubusercontent.com/26429514/229500576-ccea479f-ae4b-4f52-918a-cfd46f447e1f.png)|![image](https://user-images.githubusercontent.com/26429514/229500619-f26dc1fa-349e-4280-942f-0c4609a3cd0e.png)|![image](https://user-images.githubusercontent.com/26429514/229500657-e513df9e-9eb3-4b2e-ade3-97a2bcfefd22.png)|![image](https://user-images.githubusercontent.com/26429514/229500705-3b8240c8-e15c-49b4-a642-cb492f3f0e48.png)|![image](https://user-images.githubusercontent.com/26429514/229500743-8dd61b5f-39bd-4b08-8d15-a1dffbb24eaa.png)|![image](https://user-images.githubusercontent.com/26429514/229501077-0559c49e-1d66-4e10-ad42-dfc56f34977a.png)|

| circle | excessive | none | sharp     | speech_bubble | edged   |
|--------|-----------|------|-----------|---------------|---------|
|![image](https://user-images.githubusercontent.com/26429514/229500793-0ea3ca4d-0b6f-47d5-9c0c-bdba01cecd18.png)|![image](https://user-images.githubusercontent.com/26429514/229500852-1453ca54-5a0c-436a-aa56-cc978cb6b841.png)|![image](https://user-images.githubusercontent.com/26429514/229500953-4df0c574-97fe-422c-af41-176072f3254f.png)|![image](https://user-images.githubusercontent.com/26429514/229500917-2011435b-b09c-4892-962a-2112ff3eec5a.png)|![image](https://user-images.githubusercontent.com/26429514/229501021-725e41e7-2703-4e04-862d-61b1652335b1.png)|![image](https://user-images.githubusercontent.com/26429514/229501047-ddd9cad8-e4e4-4740-899b-15afad16dedf.png)|


</details>

# Example: Modifying frames for some vanilla advancements

```json
[
  {
    "advancement": "minecraft:story/shiny_gear",
    "frame": "minecraft:task"
  },
  {
    "advancement": "minecraft:story/cure_zombie_villager",
    "frame": "paginatedadvancements:arrow"
  }
]
```