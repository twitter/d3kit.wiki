**d3Kit** is a lightweight scaffold for building components with [d3.js](http://d3js.org/). After working on various projects, we found ourselves implementing the same block of code over and over to set the dimension, dispatch events, manage auto-resizing, etc. These repetitive tasks are extracted into d3Kit for everyone's sake.

Here are a few things d3Kit provides for you:

### d3Kit.Skeleton

Creating a skeleton does all the basic groundwork for you. Given a dom element (usually a ```<div>```), it does the following tasks:

* Creates ```<svg>``` in side the ```<div>```
* Creates ```<g>``` within the ```<svg>``` using d3's [margin convention](http://bl.ocks.org/mbostock/3019563). This ```<g>``` is called the root G and can be accessed via skeleton.getRootG() function.
* Creates an event dispatcher using d3.dispatch for this skeleton.
* When auto-resize is enabled, will dispatch ```resize``` event when the container size changes. It can listen to either ```window``` or DOM's ```resize``` event based on your settings.

### d3Kit.Chartlet

> High-level description

### d3Kit.LayerOrganizer

> High-level description

Please see [[API Reference]]