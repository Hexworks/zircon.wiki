Zircon will handle all user inputs internally (like `MouseAction`s and `KeyStroke`s) and every class
which implements [InputEmitter] will re-emit them (and also convert them into Zircon's inner representation).

All [Terminal]s and [Screen]s implement this interface so you can listen to [Input] events on them.

## Usage

