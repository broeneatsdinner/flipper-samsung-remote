# UX Contract

## Home screen

The app starts with five selectable options:

- Power
- Simulate Remote
- TV Home
- TV Settings
- TV Source

Behavior:

- Up/Down moves between options and wraps at both ends.
- OK on Power sends Samsung Power.
- OK on Simulate Remote enters physical remote mode.
- OK on TV Home sends Samsung Smarthub, then enters physical remote mode.
- OK on TV Settings sends Samsung Menu, then enters physical remote mode.
- OK on TV Source sends Samsung Source, then enters physical remote mode.
- Back exits the app.

## Simulate Remote mode

In this mode, the Flipper physical buttons control the Samsung TV. The app home screen remains in the normal Flipper orientation, but Simulate Remote mode rotates the app view for holding the Flipper sideways with the IR transmitter pointed at the TV.

- Up sends Samsung Up.
- Down sends Samsung Down.
- Left sends Samsung Left.
- Right sends Samsung Right.
- Holding Up for at least 2000 ms repeats Samsung VOL+ every 200 ms until release.
- Holding Down for at least 2000 ms repeats Samsung VOL- every 200 ms until release.
- Left and Right do not trigger volume hold.
- OK sends Samsung Select / Enter.
- Short Back sends Samsung Return / Back.
- Long Back for at least 3000 ms returns to the Home screen while Back is still held.

Short Back must not exit the app while in Simulate Remote mode.
Back release after a handled long Back must be ignored.

## IR transmit pacing

Button-triggered IR commands must be queued and sent through a paced transmit loop. Rapid repeated taps must result in distinct Samsung IR transmissions separated by at least the transmit gap.

The transmit queue must not block input handling. If it fills, the newest command may be dropped.
