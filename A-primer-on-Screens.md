A [Screen] is an in-memory representation of a [TileGrid] where you can perform all operations which are supported
by one. The main difference is that any change you make on a [Screen] will be done in a back-buffer and
you can make them visible to a [Terminal] by using the `display` method.

Any number of [Screen]s can be attached to a single [Terminal] by using `TerminalBuilder.createScreenFor` like this:

```java
import org.codetome.zircon.api.builder.TerminalBuilder;
import org.codetome.zircon.api.screen.Screen;
import org.codetome.zircon.api.terminal.Terminal;

public class Playground {

    public static void main(String[] args) {
        final Terminal terminal = TerminalBuilder.newBuilder()
                .build();

        final Screen screen = TerminalBuilder.createScreenFor(terminal);

    }
}
```

## Differences between Screens and Terminals

Like a [Terminal] a [Screen] has multiple layers of content.
 
There is a base layer which is modified when you use operations like `setCharAt` or `draw`. When you modify this
layer you need to call `refresh` on your [Screen] to make the changes visible.

**Above** the base layer there is the *component layer*. This layer is not present in [Terminals] since only
 [Screen]s implement the [ContainerHandler] interface. When you add or remove components to a [Screen] you
implicitly modify this layer and the [Screen] is refreshed automatically.

As with [Terminal]s [Screen]s support adding and removing [Layer]s. Read the [relevant Wiki page][layers] to learn more.

> When you display a [Screen] all components on it are converted to [Layer]s and copied over to the [Terminal].
> This is handled internally and you needn't worry about it. **Note that** any transparency you have will be
> carried over to the [Terminal].

## Usage

[Screen] have two methods which you can use to either `refresh` or `display` a [Screen]:

- `display` copies the in-memory contents of your [Screen] to the [Terminal] it is attached to
  regardless of the changes you made to the [Screen] itself.
- `refresh` only copies the parts of your [Screen] which were changed since the last `refresh` or `display` operation.

Use `display` when you want to overwrite **all** of the current contents of the [Terminal] (for example if previously
another [Screen] was `display`ed on the [Terminal]). Use `refresh` if you did not switch [Screen]s but your current
[Screen]'s contents were changed.

Here is how you can attach multiple [Screen]s to a [Terminal] and switch between them:

```java
import org.codetome.zircon.api.Position;
import org.codetome.zircon.api.Size;
import org.codetome.zircon.api.builder.TerminalBuilder;
import org.codetome.zircon.api.component.Button;
import org.codetome.zircon.api.component.builder.ButtonBuilder;
import org.codetome.zircon.api.resource.CP437TilesetResource;
import org.codetome.zircon.api.resource.ColorThemeResource;
import org.codetome.zircon.api.screen.Screen;
import org.codetome.zircon.api.terminal.Terminal;

public class Playground {

    public static void main(String[] args) {
        final Terminal terminal = TerminalBuilder.newBuilder()
                .initialTerminalSize(Size.of(20, 10))
                .font(CP437TilesetResource.TAFFER_20X20.toFont())
                .build();

        final Screen screen0 = TerminalBuilder.createScreenFor(terminal);
        final Button next = ButtonBuilder.newBuilder()
                .text("Next")
                .position(Position.OFFSET_1x1)
                .build();
        screen0.addComponent(next);

        final Screen screen1 = TerminalBuilder.createScreenFor(terminal);
        final Button prev = ButtonBuilder.newBuilder()
                .text("Prev")
                .position(Position.OFFSET_1x1)
                .build();
        screen1.addComponent(prev);

        next.onMouseReleased((mouseAction -> screen1.display()));
        prev.onMouseReleased((mouseAction -> screen0.display()));

        screen0.applyColorTheme(ColorThemeResource.ADRIFT_IN_DREAMS.getTheme());
        screen1.applyColorTheme(ColorThemeResource.AFTER_THE_HEIST.getTheme());

        screen0.display();
    }
}
```

## Components

When you use [Component]s you don't have to `refresh` a `Screen` after each component interaction: the `Screen` will
be refreshed automatically. You can read about how the component system works [here][components].

## Caveats

There are some caveats when working with [Screens]. When you `display` a [Screen] it is `activate`d and it will
start listening to component-related events. Conversely if another [Screen] is displayed the currently displayed
one is `deactivate`d so it won't get any events. This means that any listeners / callbacks you attach to components
will only be fired if their parent [Screen] is *active*.

The component system does not handle resizing yet so you should either *disable* resizing or handle it by hand.
**Note that** this feature is on the Roadmap and will be implemented later.

[layers]:https://github.com/Hexworks/zircon/wiki/How-Layers-work
[components]:https://github.com/Hexworks/zircon/wiki/The-component-system

[resource-handling]:https://github.com/Hexworks/zircon/wiki/Resource-Handling
[design-philosophy]:https://github.com/Hexworks/zircon/wiki/The-design-philosophy-behind-Zircon
[color-themes]:https://github.com/Hexworks/zircon/wiki/Working-with-ColorThemes
[layers]:https://github.com/Hexworks/zircon/wiki/How-Layers-work
[inputs]:https://github.com/Hexworks/zircon/wiki/Input-handling
[components]:https://github.com/Hexworks/zircon/wiki/The-component-system
[shapes]:https://github.com/Hexworks/zircon/wiki/Shapes
[animations]:https://github.com/Hexworks/zircon/wiki/Animation-support

[ComponentContainer]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/hexworks/zircon/api/component/ComponentContainer.kt
[CP437TilesetResources]:https://github.com/Hexworks/zircon/blob/master/zircon.jvm/src/main/kotlin/org/hexworks/zircon/api/CP437TilesetResources.kt
[Layers]:https://github.com/Hexworks/zircon/blob/master/zircon.jvm/src/main/kotlin/org/hexworks/zircon/api/Layers.kt
[TileColors]:https://github.com/Hexworks/zircon/blob/master/zircon.jvm/src/main/kotlin/org/hexworks/zircon/api/TileColors.kt
[Modifiers]:https://github.com/Hexworks/zircon/blob/master/zircon.jvm/src/main/kotlin/org/hexworks/zircon/api/Modifiers.kt
[AppConfigs]:https://github.com/Hexworks/zircon/blob/master/zircon.jvm/src/main/kotlin/org/hexworks/zircon/api/AppConfigs.kt

[Application]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/hexworks/zircon/api/application/Application.kt
[Renderer]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/hexworks/zircon/internal/renderer/Renderer.kt
[Shape]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/hexworks/zircon/api/shape/Shape.kt
[ShapeFactory]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/hexworks/zircon/api/shape/ShapeFactory.kt
[ColorTheme]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/hexworks/zircon/api/component/ColorTheme.kt
[TileColor]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/hexworks/zircon/api/color/TileColor.kt
[StyleSet]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/hexworks/zircon/api/graphics/StyleSet.kt  
[Component]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/hexworks/zircon/api/component/Component.kt
[Button]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/hexworks/zircon/api/component/Button.kt
[Panel]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/hexworks/zircon/api/component/Panel.kt
[DrawSurface]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/hexworks/zircon/api/behavior/DrawSurface.kt
[Layerable]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/hexworks/zircon/api/behavior/Layerable.kt
[Layer]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/hexworks/zircon/api/graphics/Layer.kt
[ANSITileColor]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/hexworks/zircon/api/color/ANSITileColor.kt
[Tile]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/hexworks/zircon/api/data/Tile.kt
[Modifier]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/hexworks/zircon/api/modifier/Modifier.kt
[Input]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/hexworks/zircon/input/Input.kt
[TileGraphic]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/hexworks/zircon/api/graphics/TileGraphic.kt
[Screen]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/hexworks/zircon/api/screen/Screen.kt
[InputEmitter]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/hexworks/zircon/api/behavior/InputEmitter.kt
[TileGrid]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/hexworks/zircon/api/grid/TileGrid.kt

[SwingApplications]:https://github.com/Hexworks/zircon/blob/master/zircon.jvm.swing/src/main/kotlin/org/hexworks/zircon/api/SwingApplications.kt