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
* Window class - serves as a conduit between the functionality provided by the backend package and everything external to it.
* Various Abstract Classes - PollyObject, ColorfulObject, Shape, ListenerObject, TextObject
* objects sub-package
   - Various concrete classes 
   - Object Factory - instanciates new concrete PollyObjects
* DrawSpace - a concrete class extending ColorfulObject that acts as an instance of a slide

#### Window Class 
#### Abstract Classes
#### Concrete Classes
#### DrawSpace Class 

