The workflow editor allows to analyse data by building a workflow of Sakura operators.

The [initial design](Workflow-Editor-Internship) was done as part of an internship.

### Planned features
* Use the 'online' flag of operators and links: update GUI (grey out offline items), in order to show the user that some parts of a workflow are currently unavailable (daemon is down).
* Manage partial results: use time credits when requesting data to the hub (as the map operator does), and let the user know when data is not complete or computed on partial data.