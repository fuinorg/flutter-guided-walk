## Unreleased

- What stands in a `WalkSecret` is left out of the window's state also inside a button's label or a
  dialog's title, where it was sent as text.
- While a tooltip or a menu of a `WalkSecret` is open, no picture of the window is taken, and the
  menu's entries are left out of its state: both stand above the window, where they were not blanked.
- Closing the walk's window no longer fails when its socket's file is gone already.

## 0.3.0

- The panel's own window is started at most once at a time. One that does not answer on the socket
  within a few seconds is ended, and the panel stays beside the window and says so.
- `panel-window.json` notes the panel as detached only once its window answers.
- A walk put away starts shown again when the app starts again.
- Window processes the walk started end with the app.
- The field to write in keeps four lines however long a step is; `commentLines` on `WalkFrame`,
  `WalkWindowApp` and `WalkPanel` sets another number.
- **Breaking:** `WalkWindowHost.start` returns the `Process` it started, or null.

## 0.2.0

Initial code commit
