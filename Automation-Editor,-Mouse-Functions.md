**mousePressEvent**

- right mouse button pressed and edit mode is DRAW

```
    m_pattern->removeValue(it.key())
    m_action = NONE
```

- left mouse button pressed

```
    m_pattern->addJournalCheckPoint()
    m_action = MOVE_VALUE
```


**mouseReleaseEvent**

- right button released

```
    m_action = NONE
    applyDragValue not called
```

- left mouse button released

```
    m_action is still NONE
    m_action = MOVE_VALUE
    m_pattern->applyDragValue()
    m_action is set back to NONE
```

**mouseMoveEvent**

- left mouse button down and DRAW

```
    no unique commands for that condition
    m_action = NONE
    drawLine is called
    m_pattern->setDragValue()
```

**wheelEvent**

**mouseDoubleClickEvent**

Back to [Automation Editor](https://github.com/tecknixia/lmms/wiki)