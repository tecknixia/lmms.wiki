# Toolbar

**editActionsToolBar**

`	DropToolBar *editActionsToolBar = addDropToolBarToTop(tr("Edit actions"));`

**editModeGroup**

`	ActionGroup* editModeGroup = new ActionGroup(this);`

**Actions**

* drawAction
* eraseAction
* selectAction
* moveAction

```
	AutomationEditor::s_drawAction = editModeGroup->
		addAction(embed::getIconPixmap("edit_draw"),
		tr("Draw mode (Shift+D)"));
	AutomationEditor::s_drawAction->setShortcut(Qt::SHIFT | Qt::Key_D);
	AutomationEditor::s_drawAction->setChecked(true);

	AutomationEditor::s_eraseAction = editModeGroup->
		addAction(embed::getIconPixmap("edit_erase"),
		tr("Erase mode (Shift+E)"));
	AutomationEditor::s_eraseAction->setShortcut(Qt::SHIFT | Qt::Key_E);

	AutomationEditor::s_selectAction = editModeGroup->
		addAction(embed::getIconPixmap("edit_select"),
		tr("Select mode (Shift+S)"));
	AutomationEditor::s_selectAction->setShortcut(Qt::SHIFT | Qt::Key_S);

	AutomationEditor::s_moveAction = editModeGroup->
		addAction(embed::getIconPixmap("edit_move"),
		tr("Move Selection mode (Shift+M)"));
	AutomationEditor::s_moveAction->setShortcut(Qt::SHIFT | Qt::Key_M);
```

**setEditMode**

```
void AutomationEditor::setEditMode(AutomationEditor::EditModes mode)
{
	if (m_editMode == mode)
		return;

	m_editMode = mode;
	switch (mode)
	{
	case DRAW:
	case ERASE:
	case SELECT:
		removeSelection();
		break;
	case MOVE:
		m_selValuesForMove.clear();
		getSelectedValues(m_selValuesForMove);
	}
	update();
}
```

```
connect(editModeGroup, SIGNAL(triggered(int)), m_editor, SLOT(setEditMode(int)));
	-> QAction
		-> AutomationEditor::setEditMode(int mode)
			-> setEditMode((AutomationEditor::EditModes) mode);
				-> AutomationEditor::EditModes

				- (enum) DRAW, ERASE, SELECT, MOVE (in header file)
				- the order of EditModes in header file
				 determines which action is triggered
				- if you put 'erase' in front of 'draw',
				the draw button will erase, and erase button will draw

					-> m_editMode

		// there's two of them?
		-> AutomationEditor::setEditMode(AutomationEditor::EditModes mode)
			-> m_editMode = mode;
			-> AutomationEditor::removeSelection
			-> AutomationEditor::getSelectedValues
```

The way the code works is confusing to me, but essentially it seems to me that it just takes the signal of the buttons on the toolbar and puts m_editMode into the associated mode.

```
	editActionsToolBar->addAction(drawAction);
	editActionsToolBar->addAction(eraseAction);
	editActionsToolBar->addAction(selectAction);
	editActionsToolBar->addAction(moveAction);
```

The order of these (above) determines the order of the buttons on the toolbar.
The order does not affect the functionality

```
switch( m_editMode )
{
	case DRAW:
		if( m_mouseDownRight )
		{
			cursor = s_toolErase;
		}
		else if( m_action == MOVE_VALUE )
		{
			cursor = s_toolMove;
		}
		else
		{
			cursor = s_toolDraw;
		}

		break;
	case ERASE: cursor = s_toolErase; break;
	case SELECT: cursor = s_toolSelect; break;
	case MOVE: cursor = s_toolMove; break;
}
QPoint mousePosition = mapFromGlobal( QCursor::pos() );
	if( cursor != NULL && mousePosition.y() > TOP_MARGIN + SCROLLBAR_SIZE)
	{
		p.drawPixmap( mousePosition + QPoint( 8, 8 ), *cursor );
	}
```

**Draw Button**

**Erase Button**

**Select Button**

**Move Button**

**Invert**

**Discrete Progression**

**Linear Progression**

**Cubic Hermite Progression**

**Cut Button**

**Copy Button**

**Paste Button**

Back to [Automation Editor](https://github.com/tecknixia/lmms/wiki/Automation-Editor)

Back to [Home](https://github.com/tecknixia/lmms/wiki)