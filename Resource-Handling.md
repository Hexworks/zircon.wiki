A *resource* in Zircon terms is an asset which comes from an external source (an `.xp` file, a `.ttf` file, etc). Zircon handles several types of *resources*, you can check the `resource` package [here](https://github.com/Hexworks/zircon/tree/master/src/main/kotlin/org/codetome/zircon/api/resource) if you want to see details.

A `*Resource` is usually an `enum` and comes with some `static` methods which help you load the given resource by hand. Most of them have `enum` values which will give you some built-in resources (like CP437 tilesets). See more details below.

## Fonts

Zircon handles multiple types of `Font`s. Currently there is support for *physical fonts* (in the form of `.ttf` files), graphic tilesets and CP437 tilesets.

### Physical fonts

### CP437 tilesets

### Graphic tilesets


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

