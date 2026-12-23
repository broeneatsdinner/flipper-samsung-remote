# Screens

ASCII mockups of the app's two screens. They show the text and layout drawn by `samsung_remote.c`, not exact pixels or fonts.

## Home screen

Normal Flipper orientation, 128x64 pixels. `>` marks the selected entry, which is `Power` when the app starts.

```text
+--------------------------------+
| Samsung Remote                 |
|                                |
|> Power                         |
|  Simulate Remote               |
|    TV Home                     |
|    TV Settings                 |
|    TV Source                   |
+--------------------------------+
```

- Up/Down: move the cursor, wrapping at both ends
- OK: run the selected entry
- Back: exit the app

`Power` stays on this screen. The other four entries open the physical remote screen.

## Physical remote screen

Rotated orientation, 64x128 pixels. Hold the Flipper sideways with the IR transmitter pointed at the TV.

```text
+----------------+
| Samsung        |
| Remote         |
|                |
| Arrows         |
|   = TV nav     |
|                |
| OK             |
|   = Select     |
|                |
| Hold U/D       |
|   = Vol        |
|                |
| Back           |
| = Ret/Home     |
+----------------+
```

- Arrows: TV navigation
- OK: Select
- Hold Up/Down for 2 seconds: repeat volume up/down until release
- Tap Back: TV Return
- Hold Back for 3 seconds: return to the home screen
