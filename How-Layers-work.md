A [Layer] is a specialized [TextImage] which can be drawn upon a [Layerable] object.
A [Layer] differs from a [TextImage] in the way it is handled.
It can be repositioned relative to its parent while a [TextImage] cannot.
Both [Layer]s and [TextImage]s are in-memory objects which are drawn only when the underlying [Layerable] object is drawn.

## Usage
Both the [Terminal] and the [Screen] interfaces implement [Layerable] so you can add [Layer]s on top of both of them.

[Layer]s are `push`ed from bottom to top (like a stack) and you can either `pop` a [Layer] (which will remove the last added [Layer])
or remove one by its reference (like when you use a `Set`):

```java
import org.codetome.zircon.api.Position;
import org.codetome.zircon.api.Size;
import org.codetome.zircon.api.builder.LayerBuilder;
import org.codetome.zircon.api.builder.TerminalBuilder;
import org.codetome.zircon.api.builder.TextCharacterBuilder;
import org.codetome.zircon.api.builder.TextImageBuilder;
import org.codetome.zircon.api.color.ANSITextColor;
import org.codetome.zircon.api.color.TextColorFactory;
import org.codetome.zircon.api.graphics.Layer;
import org.codetome.zircon.api.resource.CP437TilesetResource;
import org.codetome.zircon.api.terminal.Terminal;

public class Playground {

    public static void main(String[] args) {
        // we create a new terminal using TerminalBuilder
        final Terminal terminal = TerminalBuilder.newBuilder()
                .initialTerminalSize(Size.of(10, 8))
                .font(CP437TilesetResource.TAFFER_20X20.toFont())
                .build();

        Layer layer0 = LayerBuilder.newBuilder()
                .textImage(TextImageBuilder.newBuilder()
                        .filler(TextCharacterBuilder.newBuilder()
                                .foregroundColor(ANSITextColor.GREEN)
                                .backgroundColor(TextColorFactory.TRANSPARENT)
                                .character('X')
                                .build())
                        .size(Size.of(3, 3))
                        .build())
                .offset(Position.OFFSET_1x1)
                .build();

        Layer layer1 = LayerBuilder.newBuilder()
                .textImage(TextImageBuilder.newBuilder()
                        .filler(TextCharacterBuilder.newBuilder()
                                .foregroundColor(ANSITextColor.RED)
                                .backgroundColor(TextColorFactory.TRANSPARENT)
                                .character('+')
                                .build())
                        .size(Size.of(3, 3))
                        .build())
                .offset(Position.of(3, 3))
                .build();

        terminal.pushLayer(layer0);
        terminal.pushLayer(layer1);

        terminal.flush();

        terminal.popLayer();
        terminal.removeLayer(layer0);

        terminal.flush();
    }
}
```

> Note that in the above example all objects are created by using the corresponding `Builder`s:
> [LayerBuilder], [TextImageBuilder] and [TextCharacterBuilder]. This is a common pattern in Zircon and you should
> use `Builder`s for creating all Zircon objects. Read about [The design philosophy behind Zircon][design-philosophy] for more info.

## How Layers work

When drawing either a [Terminal] or a [Screen] [Layer]s are drawn on the screen from bottom to top. You can
also see layering as adding a 3rd dimension (depth, or z axis) to a two dimensional surface.

When adding a [Layer] to a [Layerable] you must supply a [Position] to it which is relative to its parent.

[Layer]s can hold [TextCharacter]s which have transparent colors (like in the example above) so keep this in mind
when you `push` [Layer]s onto a [Layerable].

[Layerable]s keep track of changes in their [Layer]s so it is enough if you call `refresh` on a [Screen] if you change
its layers.

You can move a [Layer] to a new [Position] by using the `moveTo` method without removing it from its parent.

[design-philosophy]:https://github.com/Hexworks/zircon/wiki/The-design-philosophy-behind-Zircon

[TextCharacter]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/codetome/zircon/api/TextCharacter.kt
[Position]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/codetome/zircon/api/Position.kt
[LayerBuilder]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/codetome/zircon/api/builder/LayerBuilder.kt
[TextImageBuilder]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/codetome/zircon/api/builder/TextImageBuilder.kt
[TextCharacterBuilder]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/codetome/zircon/api/builder/TextCharacterBuilder.kt
[Layerable]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/codetome/zircon/api/behavior/Layerable.kt
[Layer]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/codetome/zircon/api/graphics/Layer.kt
[Terminal]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/codetome/zircon/api/terminal/Terminal.kt
[TextImage]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/codetome/zircon/api/graphics/TextImage.kt
[Screen]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/codetome/zircon/api/screen/Screen.kt
