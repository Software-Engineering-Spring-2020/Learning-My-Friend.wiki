Before reading this document, we recommend familiarizing yourself with the [glossary](https://github.com/Software-Engineering-Spring-2020/Learning-My-Friend/wiki/Glossary)

## Overview    
Learning My Friend is an application that helps make potentially intimidating material fun and understandable for middle-school students  

This functional specification is not complete. It is a dynamic document that will continue to be updated as work on the program progresses. The layout of the screens is included here to illustrate functionality, but will likely change.  

This document also focuses on the user experience, and does not include notes about system architecture or algorithms.  

## Scenarios 
Here are a few imaginary users and how they  might use our product, to aid in our design.  

### Aadya
Aadya is a thirteen-year-old student. She doesn't know English very well and is a visual learner. She likes having images for buttons and doesn't want to read English instructions. If she does have to get help on how to use the program, she looks at the "How-To" video. Aadya doesn't get to use a computer very often. She likes that Learning My Friend is intuitive and easy to use, so she doesn't have to waste her scarce computer time learning it. Aadya is learning how to code and enjoys it, but finds it challenging and occasionally demotivating. She finds it easier to focus on her teacher's presentations if they are colorful and have fun animations. 

### Ms. Siddiqui
Ms. Siddiqui is a middle-school science teacher. She cares a lot about her students and is a bit of a perfectionist with her presentations. It's most important to her that everything works the way it's supposed to and doesn't glitch. She also wants to use more advanced features, like adding numbers on slides, and gets frustrated if she can't find easy ways to do this. She likes spending a long time making  drawings to clarify scientific concepts for her students. Ms. Siddiqui has occasional hand tremors. She prefers large, easy-to-click buttons and drawing tools like rectangles. She uses presentations in class every day, so they have to run on a Raspberry Pi machine. She also wants to be able to present even if the internet isn't working.

### Dwhani
Dwhani is seventeen years old. He wasn't able to attend school because he had to help with his father's farm, but the farm has been doing better, so now he can go to school. He's very excited to learn, but he's a little embarrassed about being older. He wants to be able to ask questions in a non-public way. He would also like to access the slides on his phone, so he can study hard and understand the information better. Dwhani has bad eyesight and appreciates large fonts. He has trouble seeing images that his teacher includes in presentations, but he has an easier time reading text, so he likes when his teacher includes captions. He's an auditory learner, so he also likes when his teacher includes sound in her presentations.

## Nongoals  
* Supporting themes and templates
* Seeing who edited past versions and specific changes  
* Allowing multiple users to edit the file at the same time  
* Importing PDFs and choosing when to loop gifs 
* Using Latex notation  
* Image citations  
* Sub-lists
* Python syntax highlighting  
* Website and comments  

## Screens and UI

**IMPORTANT NOTE**: Changes not reflected in Screens and UI
* On the object menu, underneath the trash can, we have an "Undo Delete" button. The icon is an undo arrow and a trash can.
* On the text edit menu, the "link" button will be removed. Links are automatically added in text boxes. It will be replaced with a "video edit" button, in the spot where the link button used to be. Scroll down to the "Text Edit Menu" for more info on functionality.
* On the draw menu, we have removed the "line" and "ellipse" button.  
* On the object menu, we have removed the "select" tool.  
* All buttons use text instead of symbols. 

### Screen with file menu 

<img src="https://i.imgur.com/htxdkRi.png">

### Screen with edit text menu

<img src="https://i.imgur.com/InQWat2.png">

## Screen with draw menu

<img src="https://i.imgur.com/dvcSkdv.png">

## Screen with animate menu

<img src="https://i.imgur.com/bSzVt7x.png">

# Screen in present mode

<img src="https://i.imgur.com/kHbPaPd.png">

### Top menu
* 📁 Access file menu
* 🖹 Access text edit menu
* ✎ Access draw menu
* 🌠 Access animate menu
* 🙋 Enter present mode
> Usability note: When the user enters present mode, they navigate through slides using the present menu. "Prev" goes to the previous slide, "Next" goes to the next slide, and "Esc" exits the presentation mode. (If the user presses the escape key, the entire program will exit). If a slide has animations, clicking next will play the next animation, and then go to the next slide. They can click links to open them while presenting, but can't edit any other objects.

### File menu
* 💾 Save file | Allows the user to name their file, and choose where on their computer to save it - every time it's saved, the slides are updated and posted on the website
* 🔓 Open file | Opens file explorer, allowing user to choose a file to open
* Import menu
   * 🖼 Import images | Opens file explorer, allowing user to choose an image to import
   * 🎵 Import sound | Opens file explorer, allowing user to choose an MP3 file to import
   * ▶ Import video | Opens a text box. The beginning of the YouTube url, https://www.youtube.com/watch?v=, is pre-filled. The user must type the part of the YouTube video after v=. Once they exit the text box, the video will download, and will appear on the slide when it's finished downloading.
* 🖃 Export file | Exports files into pngs, one for each slide
> Technical note: Importing sound opens a file explorer. It defaults to our library of sounds, but users can also upload their own MP3s. Import image also opens a file explorer, but we don't have any default libraries.    

### Draw menu
* ▭ Draw rectangle | User clicks and drags on the screen. They release the mouse when the shape is the desired size.
* ○ Draw circle | User clicks and drags on the screen. They release the mouse when the shape is the desired size.
* ✎ Freedraw | User drags mouse on the screen to draw lines. Line completes when the user releases their mouse.

### Text edit menu
* ℳ Change font | Displays a drop-down menu of fonts. All fonts support English and Bengali characters
* □ Insert text box | Inserts a text box in the center of the screen 
* ⬤ Bulleted list | Inserts a text box where each new line is part of a bulleted list
> Usability note: Changing the font or color, or making a list, impacts the entire text box.   

### Animate menu
* ⤳ Animate moving shape | User clicks where they want the shape to animate to. The starting point is the shape's current position.
* ○ ⬤ Fade in | Selected shape fades in from being transparent
* ⬤ ○ Fade out  | Selected shape fades out to being transparent
> Technical note: In Present mode, the first animation starts when the user clicks or hits the right arrow key, then the next animation happens. Animations are played in the order they were added in the edit screen. When slides are exported, they export what the slide looked like after all animations have been done.   

> Technical note: We export pngs from the edit screen, so all objects are guaranteed to be on the screen, even if they fade in or fade out. The objects are de-selected first.

### Object selection menu 
* 🗚 Change size | A slider: the user clicks to the left to make the object smaller, to the right to make it bigger
* ∠ Rotate |  A slider: the user clicks to the left to rotate left, to the right to rotate right
* 🗑 Delete | Removes object
* ⟲🗑 Undo Delete | Restores the last object that was deleted
* RGB color sliders |  Edits the fill color of an object 

### Slide menu
* + Insert slide | Inserts a new slide after the slide that the user is currently editing
* ↑ Move selected slide up | Moves current slide's position in slide deck
* ↓ Move selected slide down | Moves current slide's position in slide deck
* 🗑 Delete slide | Deletes slide user is currently editing