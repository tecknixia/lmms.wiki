# Core - AutomationPoint - (TODO)

AutomationPoint is a class used for storing information about automation points.  Automation points are GUI control points for the Automation Editor.

Each point will have:

* X position `MidiTime m_tick`
* Y position `float m_level`
* Old tick `MidiTime m_oldTick`
* Old level `float m_oldLevel`
* Boolean value `bool m_selected`

**Details**

* LMMS_EXPORT
* Serializing Object
* lessThan

### classNodeName

* returns string `"point"`

### nodeName

* runs classNodeName

### saveSettings

* sets attributes (pos, level) to parent object

### loadSettings

* assigns "pos" attribute to variable `m_pos`
* assigns "level" attribute to variable `m_level`

----

# Selection
* `bool m_selected`
* setSelected
* selected

returns `m_selected`

----

# Midi - Position and Length
* `bool m_isPlaying`
* `MidiTime m_oldPos`
* `MidiTime m_pos`

## Point Position

### setOldPos
### oldPos

* returns `m_oldPos`

### setPos
### quantizePos
### quantizeLevel
### quantized

### pos

* returns `m_pos`

### pos(basePos) (what is this for?  is it needed for points?)

* returns position minus base position

### Notes play, Points do not - Do we need something similar to isPlaying?

* setIsPlaying

### isPlaying

* returns `m_isPlaying`

----

# PointVector
* `typedef QVector<AutomationPoint *> PointVector`

**AutomationPattern.h**

```
public:

inline const PointVector & points() const
	{
		return m_points;
	}
```
```
private:

NoteVector m_notes;
```

**AutomationPattern.cpp**

```
PointVector AutomationPattern::mapVector()
{
	// get note-vector of current pattern
	const PointVector & points = points();
}
```

Back to [Home](https://github.com/tecknixia/lmms/wiki)