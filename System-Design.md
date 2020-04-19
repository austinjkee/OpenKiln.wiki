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
![Toolbar-Canvas Memento Composite Observer](https://github.com/austinjkee/OpenKiln/blob/master/toolbarCanvas.PNG)
