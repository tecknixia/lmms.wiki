# GUI - Editors - Automation Editor

**Goals**

* Formulate conversion between [PointVector](https://github.com/tecknixia/lmms/wiki/AutomationPoint) and [Time Map](https://github.com/tecknixia/lmms/wiki/Automation-Editor,-Time-Map)
* Use [AutomationPoint](https://github.com/tecknixia/lmms/wiki/AutomationPoint) to determine whether each point is selected or not
* Need to decide whether to keep the MOVE tool, or to use like Piano Roll
* Need to decide whether selections should be movable in SELECT mode
* [Improvements for the selection tool #4602](https://github.com/LMMS/lmms/issues/4602)
* [Select, copy, and paste in automation track #5157](https://github.com/LMMS/lmms/issues/5157)
* [#5008 Playhead: Show header line in the editors](https://github.com/LMMS/lmms/issues/5008)

----

**Other issues**
* [Off-grid automation points are not dragable. #4049](https://github.com/LMMS/lmms/issues/4049)
* [Min-max limit on Automation track #4563](https://github.com/LMMS/lmms/issues/4563)
* Need to fix playhead
* [Playhead issues #5007](https://github.com/LMMS/lmms/issues/5007)

----

**Features**

* [Toolbar](https://github.com/tecknixia/lmms/wiki/Automation-Editor,-Toolbar)
* Mouse Icons
* [Keyboard Functions](https://github.com/tecknixia/lmms/wiki/Automation-Editor,-Keyboard-Functions)
* [Mouse Functions](https://github.com/tecknixia/lmms/wiki/Automation-Editor,-Mouse-Functions)

**Draw Mode**

* [Draw Point](https://github.com/tecknixia/lmms/wiki/Automation-Editor,-Drawing-Automation-Points)
* [Move Point - Drag](https://github.com/tecknixia/lmms/wiki/Automation-Editor,-Dragging-Automation-Points)
* [Cancel Drag - Right Click](https://github.com/tecknixia/lmms/wiki/Automation-Editor,-Cancel-Drag-With-Right-Click)
* [Move Point - Wheel Scroll](https://github.com/tecknixia/lmms/wiki/Automation-Editor,-Point-Wheel-Scroll)
* [Move Point - Double Click](https://github.com/tecknixia/lmms/wiki/Automation-Editor,-Point-Double-Click)
* [Drawing Lines](https://github.com/tecknixia/lmms/wiki/Automation-Editor,-Drawing-Lines)

**Erase Mode**

* Click Erase
* Drag Erase

**Select Mode**

* [Select, copy, and paste](https://github.com/tecknixia/lmms/wiki/Select-Copy-Paste) (new strategy)
* [autoSelectCopyPaste](https://github.com/tecknixia/lmms/tree/autoSelectCopyPaste) tecknixia lmms GitHub branch
* Delete Selection
* Align points to form a line enhancement

**BUG**

```
else if( mouseEvent->buttons() & Qt::LeftButton
	&& m_editMode == SELECT
	&& m_action == SELECT_VALUES )
{
	// BUG: this causes an issue:
	//selection area automatically hit bottom

	if(level <= m_selectStartLevel)
	{
		--m_selectedLevels;
	}
}
```

**Move Mode**

* [Move a Selection](https://github.com/tecknixia/lmms/wiki/Automation-Editor,-Move-Selection)

Back to [Home](https://github.com/tecknixia/lmms/wiki)