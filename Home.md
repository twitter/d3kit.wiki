Welcome to the **d3Kit** wiki!

**d3Kit** is a lightweight scaffold for building components with [d3.js](http://d3js.org/). After working on various projects, we found ourselves implementing the same block of code over and over to set the dimension, dispatch events, manage auto-resizing, etc. These repetitive tasks are extracted into d3Kit for everyone's sake.

Here are a few things d3Kit provides for you

**d3Kit.Skeleton**

Skelton provides the core **d3Kit** functionality.

Getter Functions:

* **getCustomEventNames()** - return the list of custom events specified and chart construction.
* **getDispatcher()** - get chart internal event dispatcher.
* **getInnerWidth()** - get the width of the chart, less the margin values.
* **getInnerHeight()** - get the height of the chart, less the margin values.
* **getLayerOrganizer()** - get the charts internal layer organizer.
* **getRootG()** - get charts the root 'g' element, to which you will append the rest of the chart elements.
* **getSvg()** - get the charts 'svg' element.

    // getter & setter
    data: data,
    options: options,
    margin: margin,
    offset: offset,
    width: width,
    height: height,
    dimension: dimension,
    autoResize: autoResize,
    autoResizeDetection: autoResizeDetection,
    autoResizeToAspectRatio: autoResizeToAspectRatio,

    // functions
    hasData: hasData,
    hasNonZeroArea: hasNonZeroArea,
    mixin: mixin,
    resizeToFitContainer: resizeToFitContainer,
    resizeToAspectRatio: resizeToAspectRatio


**d3Kit.Chartlet**

**d3Kit.LayerOrganizer**
