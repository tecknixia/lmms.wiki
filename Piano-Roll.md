* Need to decide whether selections should be movable in SELECT mode
* [Improvements for the selection tool #4602](https://github.com/LMMS/lmms/issues/4602)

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

**Pattern::addNote**

* `m_notes` is a `NoteVector` in `Pattern.cpp`.
* [std::upperbound](https://en.cppreference.com/w/cpp/algorithm/upper_bound)

```
instrumentTrack()->lock();
m_notes.insert(std::upper_bound(m_notes.begin(), m_notes.end(), new_note, Note::lessThan), new_note);
instrumentTrack()->unlock();
```

Back to [Home](https://github.com/tecknixia/lmms/wiki)