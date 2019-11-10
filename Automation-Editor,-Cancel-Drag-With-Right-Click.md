Cancels drag with right click

**AutomationEditor.h**
* `float m_dragStartLevel`
* `tick_t m_dragStartTick`
* `bool m_mouseDownLeft`

**AutomationEditor.cpp**
* `m_dragStartLevel(0)`
* `m_dragStartTick(0)`
* `m_mouseDownLeft(false)`

**AutomationEditor::mousePressEvent**
```
if (mouseEvent->button() == Qt::LeftButton)
{
	m_mouseDownLeft = true;
}

if (mouseEvent->button() == Qt::LeftButton && m_editMode == DRAW)
{
	m_pattern->addJournalCheckPoint();
	m_dragStartLevel = level;
	m_dragStartTick = pos_ticks;
```

When right mouse button is clicked in draw mode, and left button is being held:

```
m_pattern->setDragValue(MidiTime(m_dragStartTick), m_dragStartLevel, true, false);
m_pattern->applyDragValue();
```

**AutomationEditor::mouseRelaseEvent**

```
if( mouseEvent->button() == Qt::LeftButton )
{
	m_mouseDownLeft = false;
	mustRepaint = true;
}
```

**AutomationEditor::paintEvent**

```
switch( m_editMode )
{
	case DRAW:
		if( m_mouseDownRight )
		if (m_mouseDownRight && !m_mouseDownLeft)
		{
			cursor = s_toolErase;
		}
```

Strange behavior occurs when using right mouse button.  Points reappear after being deleted, this prevents the user from being able to do that by changing the function of the right mouse button during a drag.

> Note that it's an unusual situation for ordinary users.
> Steps to reproduce:

>     Click an automation point and start moving it
>     While holding the left mouse button, press the right mouse button on existing points to remove them
>     Release the mouse button and add a new automation point
>     Deleted points will re-appear

> I believe m_oldTimeMap still contains deleted points, and those points are restored on the second AutomationPattern::setDragValue call.
> I think related UI part is also problematic. Once I press the right mouse button, the dragging stops. However, AutomationPattern::applyDragValue is not called in that case. It will lead to restoring deleted points from m_oldTimeMap.
- PhysSong (https://github.com/LMMS/lmms/issues/4671)

Back to [Automation Editor](https://github.com/tecknixia/lmms/wiki)