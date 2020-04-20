We've settled on a 3D drawing application to (potentially) set it apart from the other drawing applications. We have a couple different directions we could take this, like an architectural app, a 3D manufacturing app, or a video game modelling app. We can build out our research and use-case diagrams from these three ideas and let the rest of the document flow from there.

We've now decided to base our Developer's Implementation on a sort of 3D manufacturing application, like Rhino. Implementations of our framework can include a system for converting our coordinates to real world measurements of any size. The main uses of our framework will be for designing parts to be printed out later. This aligns with most to all of our use-cases and ideas for features of our framework.
  
![First Draft at Shape Creation UML](https://github.com/austinjkee/OpenKiln/blob/master/comp-builder-1.PNG)  
First draft at the Shape Creation UML  
Decided to drop the Director (no reason for multiple Builders) and to incorporate the Prototype pattern for easily copying objects  