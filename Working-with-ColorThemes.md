[ColorTheme]s are a simple form of adding consistent design to your [Component]s.

Each [ColorTheme] comes with a bunch of [TextColor]s:

- Bright foreground color: used as a foreground color to give emphasis
- Dark foreground color: simple foreground color for non-emphasized text
- Bright background color: used as background for emphasized text
- Dark background color: used as background everywhere else
- Accent color: Used as an accent on interactable components (like [Button]s)

## Caveats

- There should be enough contrast between foreground and background colors to be pleasant for the eyes.
- The same stands for bright and dark variants but the contrast should be much smaller (only to make them stand out)
- The accent color should look fine on all other colors

## Usage

You can either pick a color from the built-in ones or use a `Builder` to create your own. Note that the *Solarized*
themes are extracted from [Ethan Schoonover's famous work](http://ethanschoonover.com/solarized) and they are the
perfect example for a fine-looking color theme.

```java
import org.codetome.zircon.api.Position;
import org.codetome.zircon.api.Size;
import org.codetome.zircon.api.builder.TerminalBuilder;
import org.codetome.zircon.api.color.TextColorFactory;
import org.codetome.zircon.api.component.ColorTheme;
import org.codetome.zircon.api.component.builder.ColorThemeBuilder;
import org.codetome.zircon.api.component.builder.LabelBuilder;
import org.codetome.zircon.api.component.builder.PanelBuilder;
import org.codetome.zircon.api.resource.CP437TilesetResource;
import org.codetome.zircon.api.resource.ColorThemeResource;
import org.codetome.zircon.api.screen.Screen;
import org.codetome.zircon.api.terminal.Terminal;

import java.util.Random;

public class Playground {

    public static void main(String[] args) {
        final Terminal terminal = TerminalBuilder.newBuilder()
                .initialTerminalSize(Size.of(12, 10))
                .font(CP437TilesetResource.ROGUE_YUN_16X16.toFont())
                .build();

        final Screen screen = TerminalBuilder.createScreenFor(terminal);

        screen.addComponent(LabelBuilder.newBuilder()
                .text("Hello")
                .position(Position.OFFSET_1x1)
                .build());

        screen.addComponent(PanelBuilder.newBuilder()
                .title("Panel")
                .wrapInBox()
                .position(Position.of(1, 3))
                .size(Size.of(10, 5))
                .build());

        ColorTheme custom = ColorThemeBuilder.newBuilder()
                .accentColor(TextColorFactory.fromString("#ff0000"))
                .brightForegroundColor(TextColorFactory.fromString("#ffaaff"))
                .darkForegroundColor(TextColorFactory.fromString("#dd88dd"))
                .brightBackgroundColor(TextColorFactory.fromString("#555555"))
                .darkBackgroundColor(TextColorFactory.fromString("#222222"))
                .build();

        ColorTheme builtIn = ColorThemeResource.ADRIFT_IN_DREAMS.getTheme();

        screen.applyColorTheme(new Random().nextInt(2) > 0 ? custom : builtIn);

        screen.display();

    }
}

```

[ColorTheme]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/codetome/zircon/api/component/ColorTheme.kt
[TextColor]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/codetome/zircon/api/color/TextColor.kt
[Component]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/codetome/zircon/api/component/Component.kt
[Button]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/codetome/zircon/api/component/Button.kt
