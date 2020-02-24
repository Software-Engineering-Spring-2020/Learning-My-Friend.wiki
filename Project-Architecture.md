## NOTE: This document only outlines the general structure of the project. 
#### Detailed technical explanations can be found in the docs folder. 
Updated Feb. 23, 2020

## Overview
This project is written in Java and uses Processing and ControlP5 libraries. The driver class, LearningMyFriend, contains the main method to run the project as a whole. Within the class itself, two packages are imported and utilized heavily:
* frontend - handles the GUI system and registering user input.
* backend - provides functionality support for responding to user input.

## frontend

## backend
The design structure for the backend focuses on easy extensibility and encapsulation.
This is achieved through:
* Window class - contains all the public methods for supporting front-end functionality
* DrawSpace - a concrete class extending ColorfulObject that acts as an instance of a slide
* Various Abstract Classes and Interfaces - PollyObject, ColorfulObject, Shape, ListenerObject, TextObject
* objects sub-package
   - Various concrete classes 
   - Object Factory - instanciates new concrete PollyObjects
* SerialManager - provides saving, duplication, and loading functionality

#### Window Class 
This class serves as a conduit between the functionality provided by the backend package and everything external to it. Almost all the methods in this class are public. The class itself contains a list of DrawSpaces that function as slides and one instance of an ObjectFactory for object creation. The Window class also manages lists for storing deleted/trashed objects and copying objects. The saving, duplication, and loading functionality from the SerialManager is made public through the Window class.


#### DrawSpace Class 
A concrete class extending ColorfulObject that acts as an instance of a slide. This class keeps a list of all PollyObjects that are part of it.


#### Abstract Classes and Interfaces
* PollyObject - Template for objects with functionality to move, rotate, and scale
* ColorfulObject (extends PollyObject) - Adds color and pen thickness functionality
* Shape (extends ColorfulObject) - Utilizes the PShape class from processing to display objects
* TextObject (extends ColorfulObject) - Utilizes the PFont class from processing to display text 
* ListenerObject - Interface for handling real-time user input. Adds interactivity functionality


#### Sub-Package
* Concrete Classes
   - Curve (extends ColorfulObject) - Handles creation and display of bezier curves
   - FreeForm (extends Shape) - Handles user free-hand drawn line designs
   - Image (extends PollyObject) - Supports the import, save, and display of images from the user 
   - InteractiveTextBox (extends TextObject) - Display dynamic text to the slide (Supports interactivity)
   - Comment (extends TextObject) - Type of text which only displays to the slide if comment-mode is enabled (Does not support interactivity).
* ObjectFactory - Factory to allow for object creation and instanciation

