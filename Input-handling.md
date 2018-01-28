Zircon will handle all user inputs internally (like `MouseAction`s and `KeyStroke`s) and every class
which implements [InputEmitter] will re-emit them (and also convert them into Zircon's inner representation).

All [Terminal]s and [Screen]s implement this interface so you can listen to [Input] events on them.

## Usage

```java
import org.codetome.zircon.api.Size;
import org.codetome.zircon.api.builder.TerminalBuilder;
import org.codetome.zircon.api.input.KeyStroke;
import org.codetome.zircon.api.input.MouseAction;
import org.codetome.zircon.api.resource.CP437TilesetResource;
import org.codetome.zircon.api.terminal.Terminal;

public class Playground {

    public static void main(String[] args) {
        final Terminal terminal = TerminalBuilder.newBuilder()
                .initialTerminalSize(Size.of(30, 20))
                .font(CP437TilesetResource.ROGUE_YUN_16X16.toFont())
                .build();

        terminal.onInput((input -> {
            if(input.isKeyStroke()) {
                KeyStroke keyStroke = input.asKeyStroke();
                // do something with the key stroke
            } else if(input.isMouseAction()) {
                MouseAction mouseAction = input.asMouseAction();
                // do something with the mouse action
            }
        }));

    }
}
```

Handling [Input]s is as simple as the code snippet above. Peruse the [Input] class if you want to know
what kind of information they hold.

[Input]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/codetome/zircon/api/input/Input.kt
[Screen]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/codetome/zircon/api/screen/Screen.kt
[InputEmitter]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/codetome/zircon/api/behavior/InputEmitter.kt
[Terminal]:https://github.com/Hexworks/zircon/blob/master/zircon.core/src/main/kotlin/org/codetome/zircon/api/terminal/Terminal.kt
