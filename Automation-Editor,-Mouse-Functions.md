**mousePressEvent**

**mouseReleaseEvent**

**mouseMoveEvent**

**wheelEvent**

**mouseDoubleClickEvent**

**Dragging automation points**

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

Back to [Automation Editor](https://github.com/tecknixia/lmms/wiki)