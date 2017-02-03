## Vue générale

![Archi Sakura](https://github.com/eduble/sakura/wiki/images/archi-sakura.png)

## Dataflow and UI events

We minimize computation and memory usage by computing and transmitting only the data displayed on the user interface.
For example, if the user displays an operator's output page 1, we compute and transfer only the data of this page.

This implies that we have a **pull-based model**:
- The GUI pulls data from an operator.
- An operator pulls data from its source operators.
This is easily and efficiently implemented by using python generators (cf. the _yield_ keyword).

Some operators may provide advanced interactive visualization.
In this case, the GUI has to send **events** to the operator on daemon's side in order to modify its behaviour dynamically.
Those events are not part of the data flow.

Let's illustrate this with a **Map operator**.
This operator allows to:
* display an interactive map (the user may move, zoom in and out)
* display markers given on operator's input
* let the user draw one or more polygons to select geographical regions of interest (ROIs)
* output markers belonging to the selected ROIs

Here is a sample workflow using this operator:
![map-operator-workflow.png](https://github.com/eduble/sakura/wiki/images/map-operator-workflow-1.png)

On this drawing, the user clicked on the "Map" tab of the operator.
In order to display markers on the map, a data flow is setup:

`OpSrc --A--> Map --B1--> User`

This allows to minimize the data that is sent up to the user.

This operator also allows the user to select a ROI by drawing a polygon. 
