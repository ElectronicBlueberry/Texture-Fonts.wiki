# Texture Fonts

## About

Texture Fonts is a Godot plugin that allows for the creation of custom fonts from textures inside of Godot's editor.

## Getting Started

Download the plugin from the [Releases](https://github.com/ElectronicBlueberry/Texture-Fonts/releases) section, and enable it.

Alternatively, you can look at some examples from [this repository](https://github.com/ElectronicBlueberry/Texture-Fonts).
Press "Code 🠻", "Download Zip", extract the files, and open the .project file with Godot.

### Creating your first Font

To create a new font, right click in Godot's "FileSystem" dock, and choose  "New Resource...".
Then, search for "TextureFont" under `Resource > Font > BitmapFont > TextureFont` and press "Create".

You will need a texture containing some of the characters you wish to add as a font.
Create one in any graphics application, or take one from the examples in the repository.

[[img/aseprite_font_example_1.png]] |
--- |
_example font texture in Aseprite_ |

The characters on your texture need to be equally spaced horizontally and vertically.
For this, I like to draw a grid before adding any characters.
The grid can be removed before importing the texture into Godot, or kept, if there is a gap between the characters and the texture.
If you have some characters which are much larger than others, use a separate texture. Only the characters on the same texture need to have the same size.

Don't worry if some characters like "p, y or q" are "floating" above the baseline.
Their offset can be adjusted later on.

#### Phantom Space

You do not need to add a empty space to your image for the "space" character. If you do not define a space character, one will be created for you. Also see: [Increasing the Width for your Space Character](#increasing-the-width-for-your-space-character).

### Loading a Texture

To load your texture into the font, press "Add" in the files section, and choose your font from the file system.

[[img/font_editor_1.png]] |
--- |
_new font after selecting and loading example texture_ |

Now you will need to adjust some settings to load the font properly.

First, type out every character which appears on the texture into the "Characters in Texture" section. Add a line-break for every row in your texture. This way the texture font will know what character codes to add.

Then you will need to adjust the "Rect" settings. These settings dictate what character code will be mapped to which part of your texture.

- Rect Size - is the area your individual characters each fit into.
- Rect Gap - is the gap between your characters in the image. if you used a grid in your image, you can use this property to exclude it from the final font.
- Texture Offset - is the offset your first character has from the upper left corner of your image.

You can use the "View Texture" field, to check if you got the settings right.
Hover over the characters in your texture, and check if each character fits into the red bounding box, and has the correct character associated with it.

[[img/font_editor_2_wrong.png]] | [[img/font_editor_2_correct.png]]
------ | ------
_wrong texture settings_ | _correct texture settings_

You can pan the preview by dragging it, and zoom in/out with your mouse wheel.

We will ignore the "Upscale Texture" option for now. If you are interested in upscaling your texture, see [Upscaling Fonts](#upscaling-fonts) for details.

### Adjusting Font Settings

#### General Font Settings

Your font will need some global settings before it looks good.
Open the "Font Settings" Tab, and have a look at the available options.

[[img/font_editor_3.png]] |
--- |
_the font settings for the "Coloful Block Font" example_ |

You can test your font right away in the "Preview" section. Choose a background color which contrasts the color of your font, and type away.

Your font will most likely look strange in some places, and you will need to adjust some settings.

First, lets go over some general font-wide settings under the section "Font Settings".

- Height - the total height your font occupies in text. Usually this is your "Rect Size" y value, plus some spacing.
- Gap - the gap, or "advance", between each character.
- Horizontal Align - changes the align of every character in the x axis, moving it left or right.
- Vertical Align - changes the align of every character in the y axis.
- Ascent - only has a effect when combining multiple fonts. See "Extending other Fonts" (TODO) for details.
- Monospaced - when this option is selected, all you characters will be treated as having the same width, which is that of your "Rect Size" width of your first texture.

Play around with these settings, and watch your font change in the Preview.

#### Setting Apply Delay

You might notice a delay between adjusting the settings and seeing changes in the editor. This delay is intentional. It avoids rebuilding the font too often, as this can become computationally expensive. Instead, the editor will wait for a short while after your last change, and then compile all changes at once, saving your font in the process.

#### Kerning Pairs

[[img/font_editor_4.png]] |
--- |
_example kerning pair_ |

Some of your characters might seem a bit too far away from each other. This often happens when large overhanging characters, like capital "T", are next to small charters.

Since this only happens between some pairings, this needs to be adjusted on a per-pairing basis. This is what "Kerning Pairs" are for.

Put a character into the "from" and "to" sections, and set a kerning. The kerning is how much the characters will be pressed together. Negative values will increase the gap between certain pairs.

You can put multiple characters into the "from" and "to" fields, and all possible pairs between these characters will be created with the set kerning value. This saves you from having to declare too many kerning pairs manually on large fonts.

Example:

`from: ab to: dz kerning: 4` would produce following kerning pairs in the resulting font:

from | to | kerning
---- | -- | -------
a | d | 4
a | z | 4
b | d | 4
b | z | 4

#### Char Settings

[[img/font_editor_5.png]] |
--- |
_Char settings from the default font, for the_ space _character,_ j _,_ p _,_ g _,_ q _and_ y |

Some characters might have strange positioning, being too high, low, or wide. The letter "j" is often too wide, as it's tail could slip under most other characters, saving space.

You can adjust the positioning of individual characters by adding a "Char Setting" for it.

Following settings are available:

- Advance - additional width to add to your character. Can be negative, decreasing the width of a character.
- Offset - moves the alignment of the character in the font. Can be used together wit a negative advance, to overlap characters.

Like for [Kerning Pairs](#kerning-pairs), you can apply this setting to multiple characters at once, by putting multiple letters into the `for` field.

#### Increasing the Width for your Space Character

Your space is likely very small, as it only has the width of your gap (unless your font is monospaced). To increase it, ass a Char Setting, insert a blank space into `for`, and increase the advance value.

### Done

Congrats! You now know how to make your own fonts. Go be creative, or read on for more details and advanced features.

#### Further Reading



## Editor Reference

### Font Settings

#### Height

Total height your font occupies in text. It will influence how controls expand to fit your font, as well as the spacing between lines, and the typing caret and selection markers.

#### Gap

The gap, or "advance", between each character. Can be negative.

## API Reference

## Additional Info

### Upscaling Fonts

### Extending other Fonts

### Adding Emoji
