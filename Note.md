# Core - Note

Notes are used to trigger sounds, and are represented as bars in the Piano Roll.

* LMMS_EXPORT
* Serializing Object
* lessThan

### classNodeName

* returns string `"note"`

### nodeName

* runs classNodeName

### saveSettings

* sets attributes (key, vol, pan, len, pos) to parent object

### loadSettings

* assigns "key" attribute to variable `m_key`
* assigns "vol" attribute to variable `m_volume`
* assigns "pan" attribute to variable `m_panning`
* assigns "len" attribute to variable `m_length`
* assigns "pos" attribute to variable `m_pos`
* checks for child nodes and recurses for `m_detuning` 

----

# Selection
* `bool m_selected`
* setSelected
* selected

returns `m_selected`

----

# Key
* `int m_oldKey`
* `int m_key`
* Keys
* Octaves
* Note Default Key
* setOldKey

### oldKey

* returns `m_oldKey`

### setKey

* assigns a key to `m_key`

### key

* returns `m_key`

----

# Volume
* `volume_t m_volume`
* Note Default Volume

### setVolume

* assigns a volume to `m_volume`

### getVolume

* returns `m_volume`

----

# Panning
* `panning_t m_panning`
* Note Default Panning
### setPanning

* assigns panning to `m_panning`

### getPanning

* returns m_panning

----

# Midi - Position and Length
* `bool m_isPlaying`
* `MidiTime m_oldPos`
* `MidiTime m_oldLength`
* `MidiTime m_length`
* `MidiTime m_pos`
* setIsPlaying

### isPlaying

* returns `m_isPlaying`

### Note Length
### setOldLength

### oldLength

* returns `m_oldLength`

### setLength
### quantizeLength
### length

* returns `m_length`

### Note Position
### setOldPos
### oldPos

* returns `m_oldPos`

### setPos
### quantizePos
### quantized
### pos

* returns `m_pos`

### pos(basePos)

* returns position minus base position

### endPos

* returns position plus length

### midiVelocity

* returns result of qMin with 2 arguments: MidiMaxVelocity, and result of getVolume() divided by DefaultVolume

----

# Detuning
* `DetuningHelper * m_detuning`
* Detuning Helper

### detuning

* returns m_detuning

### hasDetuningInfo
### withinRange
### createDetuning
### Note Detuning

----

# NoteVector
* `typedef QVector<Note *> NoteVector`
* NoteVector PianoRoll::getSelectedNotes()
* void PianoRoll::copyToClipboard( const NoteVector & notes ) const



Back to [Home](https://github.com/tecknixia/lmms/wiki)