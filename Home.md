# Texture Fonts

## About

Texture Fonts is a Godot plugin that allows for the creation of custom fonts from textures inside of Godot's editor.

## Getting Started

Download the plugin from the [Releases](https://github.com/ElectronicBlueberry/Texture-Fonts/releases) section, and enable it.

Alternatively, you can look at some examples from [this repository](https://github.com/ElectronicBlueberry/Texture-Fonts).
Press "Code 🠻", "Download Zip", extract the files, and open the .project file with Godot.

To create a new font, right click in Godot's "FileSystem" dock, and choose  "New Resource...".
Then, search for "TextureFont" under `Resource > Font > BitmapFont > TextureFont` and press "Create".

You will need a texture containing some of the characters you wish to add as a font.
Create one in any graphics application, or take one from the examples in the repository.

![Font Example](/img/aseprite_font_example_1.png)
_example font texture in Aseprite_

The characters on your texture need to be equally spaced horizontally and vertically.
For this, I like to draw a grid before adding any characters.
The grid can be removed before importing the texture into Godot, or kept, if there is a gap between the characters and the texture.
If you have some characters which are much larger than others, use a separate texture. Only the characters on the same texture need to have the same size.

Don't worry if some characters like "p, y or q" are "floating" above the baseline.
Their offset can be adjusted later on.

## Editor Reference

## API Reference
