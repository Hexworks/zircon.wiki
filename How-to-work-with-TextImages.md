A [TextImage] is a two dimensional in-memory image composed of [TextCharacter]s. When you create one it is
held in memory but you can `draw` a [TextImage] onto any [DrawSurface] (like a [Terminal], a [Screen] or another [TextImage]).

> You can also create [Layer]s from [TextImage]s. Click [here][layers] to see how [Layer]s work.

## Usage

[TextImage]s can be created by either using a [TextImageBuilder] or the `toTextImage` factory method on a [Shape].

> You can read more about [Shape]s [here][shapes].

Let's see an example:

```java
import org.codetome.zircon.api.Position;
import org.codetome.zircon.api.Size;
import org.codetome.zircon.api.Symbols;
import org.codetome.zircon.api.builder.TerminalBuilder;
import org.codetome.zircon.api.builder.TextCharacterBuilder;
import org.codetome.zircon.api.builder.TextImageBuilder;
import org.codetome.zircon.api.color.ANSITextColor;
import org.codetome.zircon.api.color.TextColorFactory;
import org.codetome.zircon.api.graphics.TextImage;
import org.codetome.zircon.api.resource.CP437TilesetResource;
import org.codetome.zircon.api.shape.RectangleFactory;
import org.codetome.zircon.api.terminal.Terminal;

public class Playground {

    public static void main(String[] args) {
        // we create a new terminal using TerminalBuilder
        final Terminal terminal = TerminalBuilder.newBuilder()
                .initialTerminalSize(Size.of(10, 8))
                .font(CP437TilesetResource.TAFFER_20X20.toFont())
                .build();

        final TextImage background = TextImageBuilder.newBuilder()
                .size(terminal.getBoundableSize()) // you can fetch the size of a Terminal like this
                .filler(TextCharacterBuilder.newBuilder()
                        .character(Symbols.BULLET)
                        .backgroundColor(ANSITextColor.BLUE)
                        .foregroundColor(ANSITextColor.CYAN)
                        .build())
                .build();

        final TextImage rectangle = RectangleFactory.buildRectangle(
                Position.DEFAULT_POSITION,
                terminal.getBoundableSize())
                .toTextImage(TextCharacterBuilder.newBuilder()
                        .character(Symbols.BLOCK_DENSE)
                        .backgroundColor(TextColorFactory.TRANSPARENT)
                        .foregroundColor(ANSITextColor.RED)
                        .build());

        background.draw(rectangle, Position.DEFAULT_POSITION);

        // the default position is (0x0) which is the top left corner
        terminal.draw(background, Position.DEFAULT_POSITION);

        terminal.flush();
    }
}
```

## How TextImages work

As you can see in the above example the easiest way to create [TextImage]s is to use a [TextImageBuilder].
Every [TextImage] must have a `Size` but it has no [Position].
 
When you `draw` a [TextImage] to a [DrawSurface] the original image will stay the same and only the [DrawSurface]
will change which means that `draw` is a copy operation. After `draw`ing a [TextImage] you won't be able to tell
about a [TextCharacter] that it belongs to your image. If you need this kind of information look at how
[layers][layers] work.

You can draw [TextImage]s onto each other (as you can see in the example above). Keep in mind that there is a special
empty [TextCharacter] which is accessible from the [TextCharacterBuilder] like this: `TextCharacterBuilder.EMPTY`.

`EMPTY` [TextCharacter]s **will not be copied** over to the [DrawSurface] when you call `draw` so you can create
flattened layers this way (the same happens in the example above).

When you `draw` a [TextImage] onto a [DrawSurface] you also need to supply a [Position]. This will be the
[Position] on the [DrawSurface] from which the copying will start. If a [TextImage] is bigger than the target
[DrawSurface] then the characters which are out of bound will be ignored.


[shapes]:https://github.com/Hexworks/zircon/wiki/Shapes
[layers]:https://github.com/Hexworks/zircon/wiki/How-Layers-work

[Position]:https://github.com/Hexworks/zircon/blob/master/src/main/kotlin/org/codetome/zircon/api/Position.blob/master/zircon.core/src/main
[Shape]:https://github.com/Hexworks/zircon/blob/master/src/main/kotlin/org/codetome/zircon/api/graphics/Shape.blob/master/zircon.core/src/main
[TextImageBuilder]:https://github.com/Hexworks/zircon/blob/master/src/main/kotlin/org/codetome/zircon/api/builder/TextImageBuilder.blob/master/zircon.core/src/main
[TextCharacterBuilder]:https://github.com/Hexworks/zircon/blob/master/src/main/kotlin/org/codetome/zircon/api/builder/TextCharacterBuilder.blob/master/zircon.core/src/main
[TextImage]:https://github.com/Hexworks/zircon/blob/master/src/main/kotlin/org/codetome/zircon/api/graphics/TextImage.blob/master/zircon.core/src/main
[TextCharacter]:https://github.com/Hexworks/zircon/blob/master/src/main/kotlin/org/codetome/zircon/api/TextCharacter.blob/master/zircon.core/src/main
[DrawSurface]:https://github.com/Hexworks/zircon/blob/master/src/main/kotlin/org/codetome/zircon/api/behavior/DrawSurface.blob/master/zircon.core/src/main
[Screen]:https://github.com/Hexworks/zircon/blob/master/src/main/kotlin/org/codetome/zircon/api/screen/Screen.blob/master/zircon.core/src/main
[Terminal]:https://github.com/Hexworks/zircon/blob/master/src/main/kotlin/org/codetome/zircon/api/terminal/Terminal.blob/master/zircon.core/src/main
[Layer]:https://github.com/Hexworks/zircon/blob/master/src/main/kotlin/org/codetome/zircon/api/graphics/Layer.blob/master/zircon.core/src/main