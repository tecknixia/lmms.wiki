

# Cancel drag after drawing line

This feature uses two variables to record the location of the point at the start of the drag

    float m_dragStartLevel
    tick_t m_dragStartTick

They are assigned the point location in mousePressEvent

	if( mouseEvent->button() == Qt::LeftButton &&
					m_editMode == DRAW )
	{
		m_pattern->addJournalCheckPoint();
		m_dragStartLeve = level;
		m_dragStartTick = pos_ticks;

When right mouse button is clicked, and m_action is MOVE_VALUE, the stored point location is sent to setDragValue to move the point back to it's original position, then apply dragValue is called to stop dragging.

	if (m_action == MOVE_VALUE)
	{
		m_pattern->setDragValue(MidiTime(m_dragStartTick), m_dragStartLevel,
			true, false);
		m_pattern->applyDragValue();
	}

Now the cursor is over another point, and m_action is still MOVE_VALUE, and both mouse buttons are down, this condition allows dragging in mouseMoveEvent, so we want to prevent dragging in this case

	if (mouseEvent->buttons() & Qt::LeftButton
		// right button held when cancelling drag
		&& !(mouseEvent->buttons() & Qt::RightButton)
		&& m_editMode == DRAW )
	{

Now that we've prevented dragging, while both buttons are down, also in mouseMoveEvent, the condition to erase is met, so we don't want to erase a bunch of stuff on accident

	// drag erase
	else if ((mouseEvent->buttons() & Qt::RightButton
		// don't want to erase when cancelling drag with left held
		&& !(mouseEvent->buttons() & Qt::LeftButton)
		&& m_editMode == DRAW)
		|| (mouseEvent->buttons() & Qt::LeftButton
		&& m_editMode == ERASE))
	{

Finally, in paintEvent, where the cursor is changed, we're not erasing, so we want to switch back to the draw tool when the drag is cancelled. That means the erase tool normally shows when the right mouse button is down, but we make an exception for when m_action is MOVE_VALUE, which is true until either button is released.

So, when we cancel a drag...

    if the right mouse button is released (left still down) cursor becomes draw tool
    if the left mouse button is released (right still down) cursor becomes erase tool

	if (m_mouseDownRight && m_action != MOVE_VALUE)
	{
		cursor = s_toolErase;
	}
	else if (m_action == MOVE_VALUE)
	{
		cursor = s_toolMove;
		if (m_mouseDownRight)
		{
			cursor = s_toolDraw;
		}
		else
		{
			cursor = s_toolMove;
		}
	}

- `m_mouseDownLeft` is created and initialized as `false`
- `m_mouseDownLeft` is set to `true` in `mousePressEvent` when the left mouse button is pressed
- `m_mouseDownLeft` is set to `false` in `mouseReleaseEvent` when the left mouse button is released
- `m_mouseDownLeft` is set to `false` right under the `drawLine` call in `mousePressEvent`
- `m_mouseDownLeft` replaces `mouseEvent->buttons() & Qt::LeftButton` in `mouseMoveEvent` where it checks for condition of the left mouse button and DRAW mode (not far from the other `drawLine` call)

> When you draw a line the last automation point drawn is selected and ready to be dragged. This is a bit unintuitive and can lead to some unexpected results which is especially prone to happen if you work fast. The resulting drag action gives the illusion that it's the line draw action that is buggy with skipped points and/or nudged levels.
**- zonkmachine**

After a line is drawn, when the user still has their finger on the left mouse button, and the mouse is moved, it is considered a drag, since the button is down when in edit mode.  It seems that the main problem is the fact that the point gets dragged when the mouse button is down, so this fix disables the drag in `mouseMoveEvent` by replacing `mouseEvent->buttons() & Qt::LeftButton` with a variable called `m_mouseDownLeft`. This way the variable can be set to false right after `drawLine` is called, and will return to true when the mouse button is clicked again.

It replaces a boolean check, for the state of the mouse (`mouseEvent->buttons() & Qt::LeftButton`) in a conditional statement, with a boolean variable that works very much the same way, except it allows the variable to be set independently without regard to the actual state of the mouse.

The problem with the mouse grabbing the last point after drawing a line is due to a condition in `mouseMoveEvent` when the left mouse button is down. I want it to function normally, except only after `drawLine` in `mousePressEvent` is called. This prevents that condition from being true, even though the mouse button is down (so the point is not being dragged when moving the mouse). Once the left mouse button is released, operation returns to normal.

Back to [Automation Editor](https://github.com/tecknixia/lmms/wiki)