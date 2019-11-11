**Buttons**

* RMB = right mouse button
* LMB = left mouse button

**Modes**

* Edit Modes (m_editMode):
    * DRAW, ERASE, SELECT, MOVE
* Actions (m_action):
    * MOVE_VALUE, MOVE_SELECTION

**mousePressEvent**

- RMB pressed && DRAW
```
    m_pattern->removeValue(it.key())
    m_action = NONE
```
- LMB pressed
```
    m_pattern->addJournalCheckPoint()
    m_action = MOVE_VALUE
```

**mouseReleaseEvent**

- RMB released
```
    m_action = NONE
    applyDragValue not called
```
- LMB released
```
    m_action is still NONE
    m_action = MOVE_VALUE
    m_pattern->applyDragValue()
    m_action is set back to NONE
```

**mouseMoveEvent**

- LMB down && DRAW
```
    no unique commands for that condition
    m_action = NONE
    drawLine is called
    m_pattern->setDragValue()
```

**wheelEvent**

**mouseDoubleClickEvent**

Back to [Automation Editor](https://github.com/tecknixia/lmms/wiki/Automation-Editor)

Back to [Home](https://github.com/tecknixia/lmms/wiki)