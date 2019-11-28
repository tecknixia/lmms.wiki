# Move Point With Wheel Scroll

Allows user to place cursor over an automation point in the Automation Editor, and use scroll wheel to adjust the y level for that point.  It also improves mouse cursor interaction with the point, and shows the point's Y level when mouse cursor is over a point.

This involves the creation of a variable, and the use of `mouseMoveEvent`, `drawCross`, and `wheelEvent`.

 - A variable, `m_pointYLevel` is created and used to hold a point's Y level position.
- The value of `m_pointYLevel` is set when the mouse moves over a point.
- The value of `m_pointYLevel` changes when the mouse wheel is scrolled, and over a point.
- The point's Y level changes when the mouse wheel is scrolled, and over a point.
- If the mouse moves away from a point, the value of `m_pointYLevel` returns to `0`.
- When the value of `m_pointYLevel` is `0`, the tool tip in `drawCross` displays the Y level position of the mouse.
- When the value of `m_pointYLevel` is greater than `0`, the tool tip in `drawCross` displays the point's Y level position. 

Back to [Automation Editor](https://github.com/tecknixia/lmms/wiki/Automation-Editor)