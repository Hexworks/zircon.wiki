A *resource* in Zircon terms is an asset which comes from an external source (an `.xp` file, a `.ttf` file, etc). Zircon handles several types of *resources*, you can check the `resource` package [here](https://github.com/Hexworks/zircon/tree/master/src/main/kotlin/org/codetome/zircon/api/resource) if you want to see details.

A `*Resource` is usually an `enum` and comes with some `static` methods which help you load the given resource by hand. Most of them have `enum` values which will give you some built-in resources (like CP437 tilesets). See more details below.

## Fonts

Zircon handles multiple types of `Font`s. Currently there is support for *physical fonts* (in the form of `.ttf` files), graphic tilesets and CP437 tilesets.

### Physical fonts

Physical fonts come from a `.ttf` file. If you look into [PhysicalFontResource](https://github.com/Hexworks/zircon/blob/master/src/main/kotlin/org/codetome/zircon/api/resource/PhysicalFontResource.kt) you can see that there are some built-in `.ttf` fonts like `UBUNTU_MONO` and `ROBOTO_MONO`. There are some caveats to using them:
- **all** built-in physical fonts come form [Google Fonts](https://fonts.google.com/) and are open source
- **all** built-in physical fonts are *monospace* but not all of them are square fonts
- they are also not guaranteed to be CP437 compliant

You can load a physical font from a `.ttf` file by using `PhysicalFontResource.loadPhysicalFont` like this:

```java
PhysicalFontResource.loadPhysicalFont(16f, true, getClass().getResourceAsStream("/path/to/font.ttf"));
```

The first parameter is the *font size in pixels*, the second is a `Boolean` flag indicating whether you want to use *anti-alias* or not. The third one is an `InputStream` to the `.ttf` file.

You can use a built-in font by using the `enum` values:

```java
PhysicalFontResource.UBUNTU_MONO.toFont(16f, true);
```

### CP437 tilesets
CP437 tilesets come in the form of transparent `.png` files. You can peruse [CP437TilesetResource](https://github.com/Hexworks/zircon/blob/master/src/main/kotlin/org/codetome/zircon/api/resource/CP437TilesetResource.kt) to check the details. The rules of using CP437 tilesets:

- Your `.png` file has to have a transparent background
- You are free to use the built-in CP437 fonts as you see fit (they come from the [Dwarf Fortress Tileset Repository](http://dwarffortresswiki.org/Tileset_repository) and from [REXPaint](http://www.gridsagegames.com/rexpaint/)
- Your `.png` file must be a sprite of 16x16 character images depicting all CP437 tiles

You can use the built in CP437 tilesets by using the `enum` values:

```java
CP437TilesetResource.WANDERLUST_16X16.toFont();
```

Loading your own `Font` is also simple, you just have to provide a `width`, a `height`, and an `InputStream` which points to your file:

```java
CP437TilesetResource.loadCP437Tileset(16, 16, stream);
```

### Graphic tilesets

[Graphic tilesets](https://github.com/Hexworks/zircon/blob/master/src/main/kotlin/org/codetome/zircon/api/resource/GraphicTilesetResource.kt) are a bit more complex and they come with their own format (currently a `.zip` file containing your tile files and some metadata). Check how the `NETHACK` tileset example looks like [here](https://github.com/Hexworks/zircon/tree/master/src/main/resources/graphic_tilesets).

You can use the built-in `NETHACK` tileset like this:

```java
GraphicTilesetResource.NETHACK_16X16.toFont(new PickFirstMetaStrategy());
```

Or you can load your own `.zip` file by using `GraphicTilesetResource.loadGraphicTileset` like this:

```java
GraphicTilesetResource.loadGraphicTileset("path/to.zip", new PickFirstMetaStrategy())
```

What is a `MetadataPickingStrategy` you might ask?

### The Zircon Tileset format

The tileset format which is supported by Zircon is a `.zip` file which **must** contain a `tileinfo.yml` which is the metadata about each *tile* and at least one `.png` file which contains the tiles. `tileinfo.yml` looks like this:

```yml
# Nethack tileset ported to the Zircon tileset format
---
name: Nethack                             # The name of the tileset
size: 16                                  # The size of a tile (only square tiles are supported right now)   
files:                                    # A list of the files in this tileset
  - name: tiles.png                       # name of a file
    tilesPerRow: 40                       # The number of tiles in each row of the file
    tiles:                                # A list of **all** the tiles in this file
      - name: Giant ant                   # The name of the tile
        tags: [animal, ant, giant]        # Optional. All unique words in name will be saved as tags ('giant' and 'ant' in this case
        char: a                           # Optional. If not present the first character of the name will be used
        description: It is big.           # Optional. If not present it will be empty
      - name: Killer bee
```


## REXPaint files

You can load REXPaint files (`.xp`) by using [RexPaintResource](https://github.com/Hexworks/zircon/blob/master/src/main/kotlin/org/codetome/zircon/api/resource/REXPaintResource.kt).

Any REXPaint file is supported (even layered ones). You can load your file by calling `REXPaintResource.loadREXFile` like this:

```java
InputStream is = getClass().getResourceAsStream("/rex_files/cp437_table.xp");
REXPaintResource rex = REXPaintResource.loadREXFile(is);
```
once you loaded your `.xp` file it can be converted to Zircon `Layer`s by using `toLayerList` like this:

```java
List<Layer> layers = rex.toLayerList();
```

Read more about `Layer`s [here](https://github.com/Hexworks/zircon/wiki/How-Layers-work).

There is also a complete example which you can try out [here](https://github.com/Hexworks/zircon/blob/master/src/test/java/org/codetome/zircon/examples/RexLoaderExample.java).

## Color Themes

`ColorTheme`s are special kind of resource, and they are detailed [here](https://github.com/Hexworks/zircon/wiki/Working-with-ColorThemes).

## Animations

Animations come with their own file format (`.zap` = Zircon Animation Package). Animations are a beta feature and you can read more about them [here](https://github.com/Hexworks/zircon/wiki/Animation-support).

