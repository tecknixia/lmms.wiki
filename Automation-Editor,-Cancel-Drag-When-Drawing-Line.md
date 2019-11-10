# Cancel drag after drawing line

**Reason for Feature**

> When you draw a line the last automation point drawn is selected and ready to be dragged. This is a bit unintuitive and can lead to some unexpected results which is especially prone to happen if you work fast. The resulting drag action gives the illusion that it's the line draw action that is buggy with skipped points and/or nudged levels.
**- zonkmachine**

**Feature Function Description**

- `m_mouseDownLeft` is created and initialized as `false`
- `m_mouseDownLeft` is set to `true` in `mousePressEvent` when the left mouse button is pressed
- `m_mouseDownLeft` is set to `false` in `mouseReleaseEvent` when the left mouse button is released
- `m_mouseDownLeft` is set to `false` right under the `drawLine` call in `mousePressEvent`
- `m_mouseDownLeft` replaces `mouseEvent->buttons() & Qt::LeftButton` in `mouseMoveEvent` where it checks for condition of the left mouse button and DRAW mode (not far from the other `drawLine` call)

After a line is drawn, when the user still has their finger on the left mouse button, and the mouse is moved, it is considered a drag, since the button is down when in edit mode.  It seems that the main problem is the fact that the point gets dragged when the mouse button is down, so this fix disables the drag in `mouseMoveEvent` by replacing `mouseEvent->buttons() & Qt::LeftButton` with a variable called `m_mouseDownLeft`. This way the variable can be set to false right after `drawLine` is called, and will return to true when the mouse button is clicked again.

It replaces a boolean check, for the state of the mouse (`mouseEvent->buttons() & Qt::LeftButton`) in a conditional statement, with a boolean variable that works very much the same way, except it allows the variable to be set independently without regard to the actual state of the mouse.

The problem with the mouse grabbing the last point after drawing a line is due to a condition in `mouseMoveEvent` when the left mouse button is down. I want it to function normally, except only after `drawLine` in `mousePressEvent` is called. This prevents that condition from being true, even though the mouse button is down (so the point is not being dragged when moving the mouse). Once the left mouse button is released, operation returns to normal.

Back to [Drawing Lines](https://github.com/tecknixia/lmms/wiki/Automation-Editor,-Drawing-Lines)

Back to [Automation Editor](https://github.com/tecknixia/lmms/wiki)