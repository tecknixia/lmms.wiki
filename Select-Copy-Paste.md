# GUI - Editors - Automation Editor
# Select Copy Paste

## Copy Selection

-	copySelectedPoints --> PointVector selected_points (AutomationEditor)
-	selected_points --? getSelectedPoints()
-	getSelectedPoints (see below)

-	// to get selected points from Pattern

-	getSelectedPoints --> m_pattern->points() (AutomationEditor to AutomationPattern)
-	points() --> return m_points (AutomationPattern <PointVector>)
-	m_points --> getSelectedPoints (AutomationPattern to AutomationEditor)
-	// should place PointVector operation somewhere in Core not Gui
-	m_points PointVector --> *point (Automation Editor)
-	loop through PointVector
-	point->selected() (AutomationEditor to AutomationPoint.h)
-	selected() --> m_selected (AutomationPoint.h to AutomationPoint.cpp)
-	checks true or false (AutomationEditor)
-	// adds point to end of vector if true
-	PointVector selectedPoints.push_back(point)
-	return selectedPoints

-	// if selectedPoints is not empty

-	copyToClipboard (AutomationEditor) (see below)

## Cut Selection

-	PointVector selected_points = getSelectedPoints();

-	// if selected_points is not empty

-	addJournalCheckpoint
-	copyToClipboard (AutomationEditor) (see below)
-	Engine::getSong()->setModified();
-	loop through selected_points
-	m_pattern->removePoint(point);

-	// to remove point

-	m_pattern->removePoint(point) (AutomationEditor to AutomationPattern)
-	instrumentTrack()->lock()
-	m_points<PointVector> loop while not end
-	if iterator = _point_to_del
-	then delete *it
-	m_points.erase(it)
-	then break loop, otherwise keep iterating if not found
-	instrumentTrack()->unlock()
-	checkType()
-	updateLength()
-	emit dataChanged

-	// then

-	update() and gui->songEditor()->update(); (AutomationEditor)

## Copy to Clipboard

-	create dataFile element to store information called "point_list"
-	loop through PointVector and create clip points for clipboard
-	and save state for each one
-	set the data in a clip_content variable and set to clipboard

## Paste Points

-	check that clipboard is not empty
-	create node list
-	clearSelectedPoints
-	if list is not empty add journal checkpoint
-	loop through list to create the points
-	if at least one note gets pasted, then update song and song editor

## Delete Selected Points

-	AutomationEditor::deleteSelectedPoints()

# add a drawPointDot to AutomationEditor

Back to [Automation Editor](https://github.com/tecknixia/lmms/wiki/Automation-Editor)