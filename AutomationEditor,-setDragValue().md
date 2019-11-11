* `MidiTime & time` - x time postion
* `const float value` - y position
* `cons bool quantPos` - quantize? or no? typically `true`
* `const bool controlKey` - control key is pressed?  I guess?

```
MidiTime AutomationPattern::setDragValue(
	const MidiTime & time,
	const float value,
	const bool quantPos,
	const bool controlKey)
{
```
* function is supplied with the dragged point's coordinates
* and uses these variables at the end
* first time it runs, m_dragging is false
* it gets set to true
* as it's dragging, it skips this part

```
if( m_dragging == false )
{
	// seems quantPos is commonly sent as "true"
	// so quantization runs
	// the result is newTime
	MidiTime newTime = quantPos ? Note::quantized(time, quantization()) : time;
	// so the quantized value is removed
	// but the function still knows what time is
	this->removeValue( newTime );
	// save current time map... minus the point that is being dragged
	m_oldTimeMap = m_timeMap;
	// set dragging to true
	m_dragging = true;
}
```

* Restore to the state before it the point were being dragged
* ? Do you mean, restore the points except for the one being dragged?
* this even happens on the first run

`m_timeMap = m_oldTimeMap;`

* I don't know what this does... connect the lines between the points?

```
for(timeMap::const_iterator it = m_timeMap.begin(); it != m_timeMap.end(); ++it)
{
	generateTangents( it, 3 );
}
```

* finally we return the point being dragged
* so as long as "m_dragging" is true
* this function is resetting the map of points when the dragging started
* and returning the position of the point being dragged

```
return this->putValue( time, value, quantPos, controlKey );

}
```

I think I know what needs to be done now.

    mouseMoveEvent (src/gui/editors/AutomationEditor.cpp)
    setDragValue (src/core/AutomationPattern.cpp)

The main problem is.. each time setDragValue is run:

    it's only being passed the coordinates of one point
    it deletes the point at that time position
    takes "a picture" of the other points on the map
    sets m_dragging to true, which allows skipping of the above
    applies the picture of the points not being dragged (each time it runs) back onto the map
    then each time returns this->putValue(time, value, quantPos, controlKey)

For the basic idea of how to do this, it seems like the main thing that needs to be done is to take note of all the positions of the multiple points being moved, then delete those values from the map, and then copy the map of the others, so that you have a copy to place back onto the map each time a move is made.

I haven't yet looked at putValue in detail, might have to look at how to manage multiple points there too, but I figured it would be worth sharing this info.

Back to [Automation Editor](https://github.com/tecknixia/lmms/wiki/Automation-Editor)

Back to [Home](https://github.com/tecknixia/lmms/wiki)