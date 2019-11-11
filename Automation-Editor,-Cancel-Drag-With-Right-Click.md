# Cancel Drag With Right Click

**Reason for Feature**

An issue was submitted, showing that you could drag a point, and while still holding that point, delete other points with the right mouse button, but when you let go of the dragged point and clicked again, the other points would reappear.  Here's the original comment.

> Note that it's an unusual situation for ordinary users.
> Steps to reproduce:

> - Click an automation point and start moving it
> - While holding the left mouse button, press the right mouse button on existing points to remove them
> - Release the mouse button and add a new automation point
> - Deleted points will re-appear

> I believe m_oldTimeMap still contains deleted points, and those points are restored on the second AutomationPattern::setDragValue call.
> I think related UI part is also problematic. Once I press the right mouse button, the dragging stops. However, AutomationPattern::applyDragValue is not called in that case. It will lead to restoring deleted points from m_oldTimeMap.
>- PhysSong (https://github.com/LMMS/lmms/issues/4671)

A decision was made to fix the strange behavior by cancelling the drag with a right mouse click instead of being able to delete other points.

**Feature Function Description**

This feature uses two variables to record the location of the point at the start of the drag

**AutomationEditor.h**

* `float m_dragStartLevel`
* `tick_t m_dragStartTick`

**AutomationEditor.cpp**

* `m_dragStartLevel(0)`
* `m_dragStartTick(0)`

**AutomationEditor::mousePressEvent**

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

**AutomationEditor::mouseMoveEvent**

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

**AutomationEditor::paintEvent**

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

Back to [Dragging Automation Points](https://github.com/tecknixia/lmms/wiki/Automation-Editor,-Dragging-Automation-Points)

Back to [Automation Editor](https://github.com/tecknixia/lmms/wiki)

**Old Behavior**

After m_dragging has been set to true, while dragging...

m_oldTimeMap has a record of the points not being dragged from start of drag

When right button is pressed and edit mode is DRAW...

m_pattern->removeValue(it.key())
m_action = NONE

When right button is released...

m_action = NONE
applyDragValue not called

With left mouse button down in DRAW mode, and mouse move...

no unique commands for that condition
m_action = NONE
m_dragging is still true

When left mouse button is released...

m_action is still NONE

When left mouse button is pressed again... (this is when the points pop back up)

m_pattern->addJournalCheckPoint()
m_action = MOVE_VALUE

After that, when mouse is moved, left button held, and in draw mode...

drawLine is called
m_pattern->setDragValue() is called
m_dragging is still true
m_timeMap = m_oldTimeMap

When left mouse button is released again...

m_action = MOVE_VALUE
m_pattern->applyDragValue() is finally called
m_dragging set to false
m_action is set back to NONE

Seems that the whole time the left mouse button is being held, and the right mouse button is repeatedly clicked, neither applyDragValue nor setDragValue gets called until the left mouse button is released and pressed again.

Back to [Automation Editor](https://github.com/tecknixia/lmms/wiki/Automation-Editor)

Back to [Home](https://github.com/tecknixia/lmms/wiki)