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
* Importing videos  
* Using Latex notation  
* Image citations  
* Sub-lists^
^ May end up being a goal if it turns out to be simple to implement  

## Screens and UI

### Screen with file menu 

<img src="https://i.imgur.com/htxdkRi.png">

### Screen with edit text menu

<img src="https://i.imgur.com/7ke7DjF.png">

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
> Usability note: When the user enters present mode, they navigate through slides using the right arrow key to go to the next slide, and the left arrow key to go to a previous slide. They can also click to go to the next slide. If a slide has animations, the right arrow/clicking will play the next animation, and then go to the next slide. The user exits present by hitting escape. They can click links to open them while presenting, but can't edit any other objects.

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
* □ Insert text box
* ⬤ Bulleted list
* \# Numbered list 
* 🐍 Python 2.7 code
* 🔗 Insert link
> Usability note: Changing the font or color, or making a list, impacts the entire text box.

### Animate menu
* ⤳ Animate moving shape
* ○ ⬤ Fade in
* ⬤ ○ Fade out 
> Technical note: animations start in Present mode. The first animation starts when the user clicks (or hits the arrow keys?), then there's the next animation. When slides are exported, they export what the slide looked like after all animations have been done. 
> Open issue: If we import before or after all animations are done, objects that fade in / fade out may get cut off. Is there a way to make sure all objects on the slide are exported? 

### Object selection menu 
* ⋆ Select
* 🗚 Change size
* ∠ Rotate
* 🗑 Delete
> Technical note: Is there a way to make the object selection menu disappear when it's not being used? Only the "text" and "draw" menus require it.

### Slide menu
* + Insert slide
* ↑ Move selected slide up
* ↓ Move selected slide down
* 🗑 Delete slide
> Usability note: When you insert a slide, it inserts after the slide that is currently selected