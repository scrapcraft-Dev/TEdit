# TEdit - A Tool made for editing images and textures.

This is a simple tool built in python (Compiled which is why it says TeX and HTML), meant for modifying texture assets for Video Game Development or general image manipulation.

Currently supported import File Formats:

.png, .jpg, .jpeg, .bmp, .tiff, .webp, .ico


Currently supported export File Formats:

.png, .jpg, .jpeg, .bmp, .tiff, .webp, .ico


Working Features:

Selecting and image through File explorer
Drag and Drop

Proper sRGB detection.

UNADDED - resolution modification [scaling uniformly and non uniformly]

supports large image resolutions, the largest tested was a UDIM texture with a resolution or 6144x2048 at a loading time of roughly o.75s per UDIM tile on lower end hardware. Parsing times vary on different / higher end hardware

Alpha detection

working image previews that update when changes are made in the settings

UNADDED INTENSITY - Simple color channel swapping or more detailed channel manipulation like: inverting any color channel, setting the intensity of any channel, exporting any channel as an image, using a color channel from a different image entirely.

Customizability, in the folder path, there is a folder called "Theme" inside is a txt file with change able hex codes and fonts sizes, i suggest using an online hex code picker to preview and copy the colors.

Planned Features:

Optimization.
Full UDIM support - creating, splitting, and rearranging UDIM Tiles

quick options like a quick invert all, presets for texture maps like switching between OpenGL and DirectX Normal maps

the ability to remove any color channel

more file format support

support for engine unique texture profiles like ORM (unreal engine), HDRP (unity), or glTF

the ability to rotate or mirror any color channel


Potential Features in the Future:

Mass image importing, exporting, renaming

a built-in menu for customizing the color theme, maybe adding theme presets and stuff like that.

custom presets for streamlining specific or tedious texture editing

the option to use a folder containing a plethora of images and properly outputting edited images into an output folder

depending on if donations become a thing for the project, i may make TEdit as a plugin for some game engines like Unreal and Unity. perhaps some custom engines as well :)
