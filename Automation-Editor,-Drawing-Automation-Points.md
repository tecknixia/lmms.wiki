# Drawing Automation Points

**Goals**

* Got `paintEvent` to produce an automation point in the editor, yay!
* Fix `clearSelectedPoints()` it's causing the program to crash.
* Inspect  `xCoordOfTick` and `yCoordOfLevel`, they may also be causing program to crash

**Mouse Press Event**

Make sure click was in Automation Editor edit area.

* If mouse event Y is greater than TOP_MARGIN then continue.
* If not, don't.
* Get level of y mouse event `getLevel()`.
* If x mouse event is greater than or equal to VALUES_WIDTH, then continue.
* If not, then don't.
* Use x to determine ticks position.

Get `PointVector m_points` from `AutomationPattern`.

```
const PointVector & points = m_pattern->getPoints();
```

Declare iterator variables for the first point and end of the vector.

```
PointVector::ConstIterator it = points.begin();
PointVector::ConstIterator end = points.end();
```

Loop through point vector and to find out if mouse cursor is over an existing point.

```
while(it < end)
{
	if (pos_ticks >= (*it)->tick()
		&& (it+1 == end || pos_ticks <= (*(it+1))->tick())
		&& (pos_ticks <= (*it)->tick() + MidiTime::ticksPerBar() * 12 / m_ppb)
		&& (level == (*it)->level() || mouseEvent->button() == Qt::RightButton))
	{
		break;
	}
	it++;
}
```

**If Left Mouse Button Pressed In Edit Mode**

```
if (mouseEvent->button() == Qt::LeftButton && m_editMode == DRAW )
```

Add a journal checkpoint, which adds a record to the project history, for undo/redo.

```
m_pattern->addJournalCheckPoint();
```

// declare boolean `is_new_point` and set to `false`
// if shift is held, draw a line
// record position of click

Declare a null pointer for a newly created Automation Point.

```
AutomationPoint * created_new_point = nullptr;
```

Check if at end of vector because no points were clicked on.  If so, set `is_new_point` to `true`, and deselect any selections and create a new point.  .

```
if (it == points.end())
{				{
	// is_new_point = true;
	// clear selection
	//clearSelectedPoints();

	AutomationPoint newPoint;
	newPoint.setTick(pos_ticks);
	newPoint.setLevel(level);
	newPoint.setSelected(true);
	created_new_point = m_pattern->addPoint(newPoint);
}
```

Select new point by setting new object's `selected` property to `true`.

```
newPoint.setSelected(true);
```

* Create new point and send to `addPoint`.

**End - If at end of vector because there's no notes**

* Set new pointer `current_point` to the point at the iterator's position.

```
AutomationPoint * current_point = *it;
```

* Assign `current_point` to `m_currentPoint`

```
m_currentPoint = current_point;
```

* Record mouse click position

```
m_mouseDownTick = m_currentPosition;
m_mouseDownLevel = m_selectStartLevel;
```

Create new boolean `first` and set to `true`

```
bool first = true;
```

* Remember note starting positions.

```
point->setOldTick(point->tick());
point->setOldLevel(point->level());
```

* Loop through point vector

**if point is selected**

* figure out the bounding box of all the selected notes

**if clicked on a point - new point was not created**

```
if( !created_new_point )
{
	m_pattern->addJournalCheckPoint();
}
```

```
m_action = MOVE_SELECTION;
```

```
QCursor c( Qt::SizeAllCursor );
QApplication::setOverrideCursor( c );
```
```
Engine::getSong()->setModified();
```

* Pass new automation point in as a reference
* Insert into `m_points` PointVector for displaying points in Automation Editor
* Sort new point into vector. Why is [std::upper_bound](https://en.cppreference.com/w/cpp/algorithm/upper_bound) necessary?

```
m_points.insert(
    std::upper_bound(
        m_points.begin(), m_points.end(), &_new_point, AutomationPoint::lessThan
    ),
    &_new_point
);
```


**Mouse Move Event**

**Paint Event**

**Draw Automation Point**
* drawAutomationPoint()
* **ERROR:** request for member ‘tick’ in ‘it’, which is of non-class type ‘QVector<AutomationPoint*>::iterator {aka AutomationPoint**}’

```
int x = xCoordOfTick( it.tick() );
```

Back to [Automation Editor](https://github.com/tecknixia/lmms/wiki/Automation-Editor)

Back to [Home](https://github.com/tecknixia/lmms/wiki)