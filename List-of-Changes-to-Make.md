Changes to be made (near end of the project) ✓

* File menu: Remove "COPY/PASTE" from file menu 
* File menu: "IMPORT" button should be "IMPORT IMAGES" button. [Or drop-down for import]
* File menu: Next to "IMPORT IMAGES," there should be an "IMPORT AUDIO" button. [Or drop-down for import]
* Text edit menu: The "Font" menu should only work a few selected Bengali fonts.
* Text edit menu: There should be a "LINK VIDEO" button next to the "BULLETED LIST" button. Refer to meeting notes 03.02 for the API.
* "RESTORE TRASH" should be renamed to "UNDO DELETE." (Imo, "Restore Trash" implies that all deleted objects will be restored at once). ✓
* For the "PRESENT" navigation menu, "NEXT" should be on the right. (This isn't in the functional spec, but it's a usability thing). ✓
* Console is printing lots of statements. These should be commented out to reduce lag. ✓  

Notes from class  
* Prioritize auto-select  
* Make rectangle and oval appear onscreen with click (without dragging)
* Make program easy to install (without needing to install Java)
* Add borders on buttons so they look more like buttons
* Change font for buttons to make them more readable

Notes from testing
* Gray out buttons when you can't use them - for buttons that require an object to be selected, call isObjectsSelected() from Window class