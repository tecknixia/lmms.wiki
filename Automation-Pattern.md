# Core - Automation Pattern

**m_points**

A [QVector](https://doc.qt.io/qt-5/qvector.html) `PointVector`.  It holds pointers for the automation points displayed in the Automation Editor.

**Progression Modes**

* Discrete Progression
* Linear Progression
* Cubic Hermite Progression
* setProgressionType()
* m_progressionType
* paintEvent()
* values
    - a pointer array that holds levels of the points from valuesAfter to draw lines to
    - used in paintEvent for loop to find y coordinates and draw the lines
* nextValue
    - assigned a level value from either the current point or the next point
    - current point if the progression type is discrete
    - next point if not
    - used after for loop that uses values
* valuesAfter()
    - numValues
    - ret

* valueAt()
    - requires offset from valuesAfter numValues for loop
    - calculates slope
    - reads tangent from point


**valueAt**

It seems that the function `valueAt` is used by many automation features that use `MidiTime`.  Perhaps it would be a good idea to use this function to translate from `PointVector` to `MidiTime` when other features want to find the `value`/`level`.

- m_pattern->addJournalCheckPoint()
- m_pattern->addObject()
- m_pattern->addPoint()
- m_pattern->applyDragValue()
- m_pattern->dataChanged()
- m_pattern->disconnect()
- m_pattern->firstObject()
- m_pattern->getTension()
- m_pattern->getTimeMap()
- m_pattern->getTrack()
- m_pattern->length()
- m_pattern->name()
- m_pattern->points()
- m_pattern->progressionType()
- m_pattern->putValue()
- m_pattern->removePoint()
- m_pattern->removeValue()
- m_pattern->setDragValue()
- m_pattern->setTension()
- m_pattern->valuesAfter()

Back to [Home](https://github.com/tecknixia/lmms/wiki)