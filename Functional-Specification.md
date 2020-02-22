## NOTE: Not up to date!
Doesn't reflect our 2.21 meeting. Will try to update by Monday.

## Overview  
Learning My Friend is an application that helps make potentially intimidating material fun and understandable for middle-school students  

## Nongoals  
* Supporting themes and templates
* Seeing who edited past versions and specific changes  
* Allowing multiple users to edit the file at the same time  
* Importing PDFs and choosing when to loop gifs
* Importing videos  
* Using Latex notation  
* Image citations  
* Sub-lists/*
/* May end up being a goal if it turns out to be simple to implement  

## Screens and UI

### Screen with file menu 

<img src="https://i.imgur.com/O403GwI.png">

### Screen with edit text menu

<img src="https://i.imgur.com/dEcl9gl.png">

## Screen with draw menu

<img src="https://i.imgur.com/eKEOibI.png">

## Screen with animate menu

<img src="https://i.imgur.com/E1R9iNx.png">

# Screen in present mode

<img src="https://i.imgur.com/kHbPaPd.png">

### Top menu
* 📁 Access file menu
* 🖹 Access text edit menu
* ✎ Access draw menu
* ⤷ Access animate menu
* 🙋 Enter present mode
> Technical note: When the user enters present mode, they navigate through slides using the left and right arrow keys

### File menu
* 💾 Save file
* 🔓 Open file
* 🖼 Import images
* 🎵 Import sound
* 🖃 Export file
> Technical note: Importing sound opens a file explorer. It defaults to our library of sounds, but users can also upload their own MP3s.  

### Draw menu
* ▭ Draw rectangle
* ○ Draw circle
* ✎ Freedraw
* ⎯ Draw line
* ∿ Draw curve

### Text edit menu
* ℳ Change font
* ⬤ Bulleted list
* \# Numbered list 
> Note: I forgot the "Insert Text Box" button. This would be on the left of this menu.
> Usability note: You can make a bulleted or numbered list after you highlight the text.

### Animate menu
* ⤳ Animate moving shape
* ○ ⬤ Fade in
* ⬤ ○ Fade out 
> Technical note: animations start in Present mode as soon as the slide is first opened. When slides are exported, they export what the slide looked like after all animations have been done. 
> Open issue: If we import before or after all animations are done, objects that fade in / fade out may get cut off. Is there a way to make sure all objects on the slide are exported? 

### Object selection menu 
* ⋆ Select
* 🗚 Change size
* ∠ Rotate
> Technical note: Is there a way to make the object selection menu disappear when it's not being used? Only the "text" and "draw" menus require it.

## Scenarios

## Glossary
### Object
Technical: An object is any user-created shape or collection of shapes, including text and DrawSpaces.
Prose: Objects are everything users work with in Learning My Friend. They can be text, shapes, or even entire slides.