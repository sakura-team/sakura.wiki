## General view

_(click on image for fullscreen)_
[![Archi Sakura](https://cdn.rawgit.com/wiki/sakura-team/sakura/images/archi-sakura.svg)](https://cdn.rawgit.com/wiki/sakura-team/sakura/images/archi-sakura.svg)
## Dataflow and UI events

We minimize computation and memory usage by computing and transmitting only the data displayed on the user interface.
For example, if the user displays an operator's output page 1, we compute and transfer only the data of this page.

This implies that we have a **pull-based model**:
- The GUI pulls data from an operator.
- An operator pulls data from its source operators.

By linking elements this way, we build a **data flow**.
**The last element of the data flow is always the GUI.**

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

`OpSrc --A--> Map --B1--> GUI (Map operator)`

The Map operator discards any unrelevant data (markers outside the map region currently displayed, or any additional data column from input), which allows to minimize data transfers up to the User (and to discharge the client-side software from having to perform this filtering).

When the User interacts with the map (move, zoom in and out), some events are sent to the Map operator and caught on daemon's side, allowing to alter its behaviour (e.g. the set of markers visible on the map has to be recomputed). 

Note that _UI events are not considered a part of the data flow_. Some notes about this design choice:
* If UI events where part of the data flow, that would mean that the Map operator would have to "pull" events from the UI. Thus we would have to handle, on the UI side, asynchronous requests from the hub, which would add much complexity. 
* Sakura's design is oriented towards server-side computing, for performance reasons. Allowing the data flow to run through the GUI could lead operator developers to implement high processing complexity on the client side.
* The data flow concept does not match well some of the UI events. For example, the user may want to redraw a ROI for better precision. This implies registering a polygon, then deleting it, and registering another one. But the deletion cannot be handled when pushing elements into a flow.

As a result: **UI events are just a way to alter the operator's behaviour**.

When the user selects a ROI (by drawing a polygon), this action is notified to the Map operator instance on daemon's side (as a UI event).

After this, the Map operator is able to output only the markers contained in this ROI. The user might want to check the effect of this on the rest of the workflow, as illustrated below: 

![map-operator-workflow.png](https://github.com/eduble/sakura/wiki/images/map-operator-workflow-2.png)

In this case, the following data flow is setup:

`OpSrc --A--> Map --B2--> OpDst --C--> GUI (OpDst output view)`

## Upstreaming filters
In order to avoid huge data flows up to the operator that performs filtering, Sakura applies filters on the data source. The figure below shows how this is handled in Sakura.

[![Upstreaming filters, example 1](https://cdn.rawgit.com/wiki/sakura-team/sakura/images/sakura-filter-upstreaming-1.svg)](https://cdn.rawgit.com/wiki/sakura-team/sakura/images/sakura-filter-upstreaming-1.svg)

The Map operator knows _which filter_ should be applied, based on the interaction with the User. However, applying the filter at this step would be very inefficient, and cause a huge flow of mostly unused data up to this operator.

This is why the filter is passed to the source operator. The source operator knows _how to apply filters_ and can perform it efficiently based on the structure of data storage. 

A second example is shown below. If the data source is a spatial database (postgres + postgis) and a spatial index is properly set up, the filter will be even more efficient.

[![Upstreaming filters, example 2](https://cdn.rawgit.com/wiki/sakura-team/sakura/images/sakura-filter-upstreaming-2.svg)](https://cdn.rawgit.com/wiki/sakura-team/sakura/images/sakura-filter-upstreaming-2.svg)

This mechanism is well abstracted regarding the operator programmer. The source code of the map operator includes filtering directives, but Sakura transparently moves this part of the processing up to the source.
