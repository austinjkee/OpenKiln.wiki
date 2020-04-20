* progressing levels of UML starting from the top-most overview, to systems and their subsystems, down to individual class UMLs
  * any UML can be accompanied by additional text for further insight
* Sequence diagrams can and should be used throughout this section to help communicate how different structures displayed in the associated UML interact

**Olivia Dunbar**
The canvas and the toolbar are two separate sub systems that interact with each other through the client. The sequence diagram below demonstrates how they interact with each other to select and draw a shape onto a canvas. The toolbar has the ability to change characteristics of the shape while the client holds the current shape characteristics. The canvas will render the shape based off the shape characteristics and store the object.
![Sequence Diagram - Draw Shape](https://github.com/austinjkee/OpenKiln/blob/master/draw%20shape%20sequence%20diagram.PNG)
  
**Charlie Draper**  
  
Shape creation can best be accomplished by using a hybrid composite-builder pattern. The composite base can exist as either a leaf (one of the default shapes) or as a composite (a custom object made up of other leaves and composites). In creating these composite objects, the builder pattern can be used to easily add shapes to existing objects. Default objects with more complexity could also be defined by a specific builder algorithm. The prototype function can also be effectively welded into this design for easy copying of objects, regardless of whether they are a leaf or a composite. Finally, the canvas itself could be worked into this design as the overarching composite that holds all other elements as its children.
![Composite-Builder-Prototype Implementation](https://github.com/austinjkee/OpenKiln/blob/master/comp-build-proto.PNG)

**Sarah Wheeler**

The toolbar has an instance of the canvas, and the observer pattern is an effective way of communicating the state of the toolbar to the canvas. The toolbar (as publisher), has both a drawing mode and a select mode. When the client selects certain buttons on the toolbar that change its mode from one to the other, the canvas (i.e. subscriber) is notified and performs the subsequent drawing or viewing/selecting actions, then renders the changes made so the client can view them. The observer pattern works well for this component of the framework, because the nature and actions of the canvas depend on the toolbar's state, so any changes in the state of the toolbar should be made known to the canvas so that the proper actions can be performed and rendered for the client.

The saving and undoing features of the project can best be accomplished with the memento design pattern, which allows the toolbar to keep track of the canvas's history and restore a previous version if the undo feature is called upon. In this implementation, the memento class is nested inside of the canvas class so that the canvas has access to the properties of the memento. The toolbar stores the history in the form of a stack of mementos, and every time a change is made and rendered to the screen, a snapshot of the canvas's current state is added to this stack so that the user has the ability to revert at any point.

![Toolbar-Canvas Memento Composite Observer](https://github.com/austinjkee/OpenKiln/blob/master/toolbarCanvas.PNG)

**David Jaworski**

In order to provide a way for users to export their project in a variety of different formats, the decorator pattern was used. The ability to change the file type of a project would likely prove useful because the end-use of the framework changes by user (for example, different 3D printing technologies require different file types and the programmer may want the framework to be compatible with more than one technology). Different decorators exist to convert the project data to the user's desired file type. This conversion process entails altering the meta data associated with the file so that the operating system can read the file in the appropriate manner. The decorator was chosen because it allows for a relatively easy extension of the code, which would be beneficial if the programmer wanted to add another file format to the framework. The decorator also allows for changes to the file to be made dynamically. The toolbar controls the export method, but the responsibility of file conversion is given to the project decorators, making the code cleaner and easier to work with.


![Decorator for exporting project to different formats](https://github.com/austinjkee/OpenKiln/blob/master/revisedDec.PNG)
