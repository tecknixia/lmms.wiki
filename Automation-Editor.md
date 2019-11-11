# Automation Editor

* [Toolbar](https://github.com/tecknixia/lmms/wiki/Automation-Editor,-Toolbar)

**Automation Pattern**
* [Time Map](https://github.com/tecknixia/lmms/wiki/Automation-Editor,-Time-Map)
* [setDragValue()](https://github.com/tecknixia/lmms/wiki/AutomationEditor,-setDragValue())

**Draw Mode**

* [Dragging Automation Points](https://github.com/tecknixia/lmms/wiki/Automation-Editor,-Dragging-Automation-Points)
* [Drawing Lines](https://github.com/tecknixia/lmms/wiki/Automation-Editor,-Drawing-Lines)

**Erase Mode**

**Select Mode**

* [Select, copy, and paste in automation track issue #5157](https://github.com/LMMS/lmms/issues/5157)
* [autoSelectCopyPaste](https://github.com/tecknixia/lmms/tree/autoSelectCopyPaste) branch

**Move Mode**

Also, I believe I have figured out how the move works:

    when edit mode is entered:
    the array that holds the values for moving is cleared and a function called getSelectedValues is run
    m_selValuesForMove holds the values for the selection area
    when mouse is moved, with left button down, in MOVE mode with points selected:
    a new array is declared for the selected point's new positions
    a loop is run which assigns new positions to the new array:
    it figures out each point's new position (one at a time)
    it removes each point from their old position
    it sets each one into the new array
    after loop completes:
    m_selValuesForMove is set to the new array
    m_moveStartTick is set to the new mouse tick
    m_moveStartLevel is set to the new mouse level

* [Mouse Functions](https://github.com/tecknixia/lmms/wiki/Automation-Editor,-Mouse-Functions)

Back to [Home](https://github.com/tecknixia/lmms/wiki)