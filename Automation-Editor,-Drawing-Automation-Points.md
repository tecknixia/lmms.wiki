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

* Declare iterator as `*point`

If mouse tick position is greater than or equal to the point's position AND `point+1` is the last point or the position is less than or equal to `point+1`'s position AND `pos_ticks <= point->tick() + MidiTime::ticksPerBar() * 12 / m_ppb` AND mouse `level` is equal to the point's level or the mouse's right button is pressed, then break the loop and continue, otherwise keep looping.

* QUESTION... well, I have lots of questions...

The loop will check to see if the cursor is in the same position as a preexisting point.  If so, "`it`" will refer to that point.

* If left mouse button is pressed, within DRAW mode, declare boolean `is_new_point` and set to `false`
* create a null pointer called created_new_point.
* Check if at end of vector because no points were clicked on.

**Start - If at end of vector because there's no notes**

* Set `is_new_point` to `true`.
* Then `m_pattern->addJournalCheckPoint()` (which adds a record to the project history, for undo/redo.)
* Create a new Automation Point object.

```
AutomationPoint newPoint(pos_ticks, level);
```

Select new point by setting new object's `selected` property to `true`.

```
newPoint.setSelected(true);
```

* Create new point and send to `addPoint`.

```
AutomationPoint newPoint;
newPoint.setTick(pos_ticks);
newPoint.setLevel(level);
newPoint.setSelected(true);
created_new_point = m_pattern->addPoint(newPoint);
```

* Reset `it` so that it can be used for ops (move, resize) after this code-block.  Is this correct?

```
it = points.begin();
while(it != points.end() && *it != created_new_point)
{
	++it;
}
```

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

**if current point is not selected**

* clear selection
* set current point to selected
* moveBoundry? - what does this do?

**if new point was not created**

**Automation Pattern - Add Point**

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