**d3Kit** is a lightweight scaffold for building components with [d3.js](http://d3js.org/). After working on various projects, we found ourselves implementing the same block of code over and over to set the dimension, dispatch events, manage auto-resizing, etc. These repetitive tasks are extracted into d3Kit for everyone's sake.

Here are a few things d3Kit provides for you:

### d3Kit.Skeleton

Creating a skeleton does all the basic groundwork for you. By calling ```new d3Kit.Skeleton(element)``` (element is usually a ```<div>```), the following tasks are performed:

* Creates ```<svg>``` in side the ```element```
* Creates ```<g>``` within the ```<svg>``` using d3's [margin convention](http://bl.ocks.org/mbostock/3019563). This ```<g>``` is called the root ```<g>``` and can be accessed via skeleton.getRootG() function.
* Creates an event dispatcher using d3.dispatch for this skeleton.
* Provide function for setting the dimension, margin, etc.
* When auto-resize is enabled, will dispatch ```resize``` event when the container size changes.
* and many more...

### d3Kit.Chartlet

> High-level description

### d3Kit.LayerOrganizer

A utility for creating layers from a given config. If you have a habit of creating many ```<g>``` to layer your visual elements. This utility will let you create nested layers easily. For example,

```
var layers = new d3Kit.LayerOrganizer(d3.select('svg'));
layers.create([{'highlight': 'cursor'}, {'graph': ['axis','content']}]);
```

will give you

```
<svg>
  <g class="highlight-layer">
    <g class="cursor-layer"></g>
  </g>
  <g class="graph-layer">
    <g class="axis-layer"></g>
    <g class="content-layer"></g>
  </g>
</svg>
```

and you can access a d3 selection of each layer by its name.

```
layers.get('highlight.cursor');
layers.get('graph');
```

Please see [[API Reference]] for more details