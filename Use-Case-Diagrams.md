these should be key scenarios that have been finalized by the team depicting major user interactions of an end product, NOT your progress pieces (thats later)

**Charlie Draper**  
An end-user wants to create objects to add to their canvas. These objects can either be from the existing set of default objects or their own custom object made up of default objects.
  
This can best be accomplished by using a Hybrid Composite-Builder pattern. The composite base can exist as either a leaf (one of the default shapes) or as a composite (a custom object made up of other leaves and composites). In creating these composite objects, the builder pattern can be used to easily add shapes to existing objects. Further, the canvas itself could easily be incorporated into this tree as the overarching composite pattern that holds the rest.  
![Composite-Builder implementation for the above use-case](https://github.com/austinjkee/OpenKiln/blob/master/comp-builder.PNG)