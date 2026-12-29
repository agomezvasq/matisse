# Matisse

See photos and videos as dots, arranged by color.

Each photo becomes one dot in a color space: its angle is the photo's median hue, its distance from the center is how colorful the photo is, and its height is how light it is. A video becomes a path, with one dot per frame, or a live cloud of the pixels on screen.

![A video of a sunset drawn as a path through the color space](screenshot.png)

## Run it

It is one HTML file with no build step. It loads its photos with `fetch`, so serve the folder instead of opening the file directly:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. It needs a browser with WebGL 2, and loads three.js from a CDN.

Use **Add photos** or **Video** to open your own files, or drop them on the page. They are processed in your browser and are not uploaded.

## Controls

| Input | Action |
| --- | --- |
| Drag, scroll or pinch | Turn, move and zoom |
| Click a dot | Open the photo and burst it into its pixels, or jump to that frame of the video |
| 1 / 2 / 3 | Cylinder, Wheel, Palettes |
| Left / Right | Previous or next photo by hue, or video frame |
| Space | Play or pause the video |
| Esc | Close |

- **Median / Peak**: place each photo by its median hue or its most common one.
- **Vivid / True**: color each dot by its hue at full strength, or by its real median color.
- **Frames / Pixels**: for a video, show every frame as a dot or the pixels of the current frame.

## How it works

- Colors are measured in OKLab, where distances are close to how different two colors look.
- Hue is an angle, so the median is circular: the angle with the least total distance around the circle to every pixel. Pixels are weighted by chroma, because grey ones have no real hue.
- Distance from the center grows with the square root of the chroma, to spread out the muted colors where most photos sit. Photos that overlap are nudged apart. Video frames keep their exact positions.
- **Palettes** compares whole color distributions. Each photo's pixels are projected on 24 directions and sorted, which gives the sliced Wasserstein distance between any two photos. An exact t-SNE then lays them out in 2D.
- In the **Pixels** view, the vertex shader reads each point's color from the current video frame and works out its position.
- A video is read as at most 240 evenly spaced frames, so very short shots in a long video can be missed.

## Files

- `index.html`: the whole app
- `collections.json`: the list of photo collections, with their sources
- `landscapes/`, `paintings/`, `plants/`, `food/`, `cities/`, `space/`: one folder per collection, with small photos in `atlas.jpg`, larger ones in numbered sheets of nine, and sizes and captions in `photos.json`
- `videos/`: the sample clips
- `card.jpg`: the picture shown when the link is shared

## Photo credits

All images were resized, and some borders were cropped.

| Collection | Source | License |
| --- | --- | --- |
| Landscapes | OpenBSD developers, from [openbsd-backgrounds](https://github.com/marcespie/openbsd-backgrounds). Each photo's author is in `landscapes/photos.json` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Paintings | Hermitage Museum paintings, from [hermitage-art](https://github.com/pmilovanov/hermitage-art) | Public domain |
| Plants | [AndreyWinz](https://github.com/AndreyWinz/macro-flora-archive) and [Shail Shetye](https://github.com/shetyeshail/photos_nat_arboretum_2019) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Japanese food | [RuinDig/Yuki Uchida](https://github.com/RuinDig) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Cities | [Shail Shetye](https://github.com/shetyeshail/photos_CHI) and [Marc David Vardai](https://github.com/vardai/Photography) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Space | NASA, from [artemis-ii-wallpapers](https://github.com/JadenMajid/artemis-ii-wallpapers), and Landsat images by [Leonardo Uieda](https://github.com/leouieda/landsat-wallpapers) | Public domain |

## Video credits

The Creative Commons clips were resized and have no sound.

| Clip | Source | License |
| --- | --- | --- |
| Sunset timelapse | Andrés Gómez | |
| Flower opening | [MDN shared assets](https://github.com/mdn/shared-assets) | [CC0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Big Buck Bunny, first minute | Blender Foundation, [peach.blender.org](https://peach.blender.org/about/) | [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) |
| Sintel trailer | Blender Foundation, [durian.blender.org](https://durian.blender.org/about/) | [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) |
| Tears of Steel, one scene | Blender Foundation, [mango.blender.org](https://mango.blender.org/about/) | [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) |

---

<a href="https://claude.ai"><img src="https://cdn.simpleicons.org/claudecode" width="18" height="25" align="texttop" alt="Claude Code"></a>&nbsp; Built with the help of Claude.
