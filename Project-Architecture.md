## NOTE: This document only outlines the general structure of the project. 
#### Detailed technical explanations can be found in the docs folder. 
Updated Feb. 23, 2020

## Overview
This project is written in Java and uses Processing and ControlP5 libraries. The driver class, LearningMyFriend, contains the main method to run the project as a whole. Within the class itself, two packages are imported and utilized heavily:
* frontend - handles the GUI system and registering user input.
* backend - provides functionality support for responding to user input.

## frontend
LearningMyFriend exists external to the frontend class and drives the program by adhering to particular processing structure requirements. Handling user input is passed to the IOHandler through methods calls.
* IOHandler - Basic class to handle user input. Contains functions to recognize mouse events and key events call Window (see backend) methods which correspond to the input events.
* GUI - This class acts as the conduit to make Window (see backend) functionality accessible for the rest of the frontend that is triggered by all non-mouse and non-key events (i.e. buttons, sliders, etc.). It also instantiates all the toolbars and controllers. 
* FController - An abstract class to guide the creation of controllers. 
* FToolbar - A class to handle main (top) toolbar creation. Contains a list of the sub-toolbar FControllers.
* Abstract classes (_extend FController_) - Abstract classes that handle specific types of controllers creation and utilization (i.e. Slider, Dropdown, Button, etc.)
* fcontrollers (_subpackage_) - Various concrete classes, each representing a separate controller in the GUI (and extending one of the abstract FController sub-classes)
* controlP5 (_subpackage_) - contains functionality for adding GUI elements and controllers

#### GUI
GUI class sets up the GUI elements for the project. More detailed outline below.
* [line 28] Start of field and variable declaration
* [line 96] Class constructor, instantiates variables.
* [line 118] Start of series of methods to invoke methods within the Window class
* [line 523] (_Setup_) Calls class methods to instantiate GUI elements
* [line 566] Start of class methods mentioned above
* [line 738] Start of toolbar administration functions
* [line 806] (_display_) Handles drawing elements to the screen and resizing them should the application window change dimension

#### Abstract FController Sub-Classes
* FButton - uses controlP5 library to create a button and handle related events
* FButtonBar - uses the controlP5 library to create a buttonBar. (Declared but never instantiated or used)
* FDropdown - uses controlP5 library to create a drop-down lists  and handle related events
* FSlider - uses controlP5 library to create a slider and related events




## backend
The design structure for the backend focuses on easy extensibility and encapsulation.
This is achieved through:
* Window - contains all the public methods for supporting front-end functionality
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

