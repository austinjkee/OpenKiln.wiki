these should be key scenarios that have been finalized by the team depicting major user interactions of an end product, NOT your progress pieces (thats later)

**Charlie Draper**  
An end-user wants to create objects to add to their canvas. These objects can either be from the existing set of default objects or their own custom object made up of default objects.
  
This can best be accomplished by using a hybrid composite-builder pattern. The composite base can exist as either a leaf (one of the default shapes) or as a composite (a custom object made up of other leaves and composites). In creating these composite objects, the builder pattern can be used to easily add shapes to existing objects. Further, the canvas itself could easily be incorporated into this tree as the overarching composite pattern that holds the rest.  
![Composite-Builder implementation for the above use-case](https://github.com/austinjkee/OpenKiln/blob/master/comp-builder.PNG)

**Olivia Dunbar**
An end-user and a developer interact with similar the system for similar use cases. The biggest difference is that the developer will extend upon the use cases available in the base code to design a system that they want. On the other hand, the end-user will be able to preform the actions from the use case diagram below.![](https://github.com/austinjkee/OpenKiln/blob/master/Canvas%20Use%20Case.PNG)

For the toolbar, the developer and the end-user interact with the toolbar similarly to the canvas. The toolbar changes the characteristics of the shapes that are to be rendered onto the canvas. The user can select the shape the user wants to draw as well as the color the user wants the shape to be. The user will also be able to select the pen thickness and the mode for interacting with the canvas. The drawing mode allows the user to draw shapes on the canvas whereas the selector mode allows the user to select the shapes and rotate the canvas. ![](https://github.com/austinjkee/OpenKiln/blob/master/Use%20Case%20Toolbar.PNG)