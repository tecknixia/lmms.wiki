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
	// function is supplied with the dragged point's coordinates
	// and uses these variables at the end

	// first time it runs, m_dragging is false
	// it gets set to true
	// as it's dragging, it skips this part

```
	if( m_dragging == false )
	{
		// seems quantPos is commonly sent as "true"
		// so quantization runs
		// the result is newTime
		MidiTime newTime = quantPos  ?
				Note::quantized( time, quantization() ) :
							time;
		// so the quantized value is removed
		// but the function still knows what time is
		this->removeValue( newTime );
		// save current time map... minus the point that is being dragged
		m_oldTimeMap = m_timeMap;
		// set dragging to true
		m_dragging = true;
	}
```

	//Restore to the state before it the point were being dragged
	// ? Do you mean, restore the points except for the one being dragged?
	// this even happens on the first run

`	m_timeMap = m_oldTimeMap;`

	// I don't know what this does... connect the lines between the points?

```
	for( timeMap::const_iterator it = m_timeMap.begin(); it != m_timeMap.end(); ++it )
	{
		generateTangents( it, 3 );
	}
```

	// finally we return the point being dragged
	// so as long as "m_dragging" is true
	// this function is resetting the map of points when the dragging started
	// and returning the position of the point being dragged

```
	return this->putValue( time, value, quantPos, controlKey );

}
```

Back to [Automation Editor](https://github.com/tecknixia/lmms/wiki)