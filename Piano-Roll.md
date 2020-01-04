* Need to decide whether selections should be movable in SELECT mode

----

* QToolButton

* When user presses the left mouse button `m_moveStartX` and `m_moveStartY` get assigned to the `x` and `y` of the mouse event.

* NoteVector
```
const NoteVector & notes = m_pattern->notes();
NoteVector::ConstIterator it = notes.begin()+notes.size()-1;
```
* note_pos

* note_len

* new_note

* `m_pattern->addNote( new_note )`

* `m_action == ActionMoveNote`

* 
```
dragNotes( me->x(), me->y(),
				me->modifiers() & Qt::AltModifier,
				me->modifiers() & Qt::ShiftModifier,
				me->modifiers() & Qt::ControlModifier );
```

Back to [Home](https://github.com/tecknixia/lmms/wiki)