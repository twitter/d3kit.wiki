 > [Wiki](Home) ▸ [[API Reference]] ▸ **Skeleton**

## d3Kit.Skeleton

Creating a skeleton does all the basic groundwork for you before creating any chart. By calling ```new d3Kit.Skeleton(element)``` (element is usually a ```<div>```), the following tasks are performed:

* Creates ```<svg>``` in side the ```element```
* Creates ```<g>``` within the ```<svg>``` using d3's [margin convention](http://bl.ocks.org/mbostock/3019563). This ```<g>``` is called the root ```<g>``` and can be accessed via skeleton.getRootG() function.
* Creates an event dispatcher using d3.dispatch for this skeleton.
* Provide function for setting the dimension, margin, etc.
* When auto-resize is enabled, will dispatch ```resize``` event when the container size changes.

### Getter functions

<a name="getCustomEventNames" href="Skeleton#getCustomEventNames">#</a> skeleton.<b>getCustomEventNames()</b>

Returns the list of custom events passed to the chart constructor.

* **getCustomEventNames()** - returns the list of custom events passed to the chart constructor.
* **getDispatcher()** - returns the chart's internal event dispatcher.
* **getInnerWidth()** - returns the width of the chart, less the left and right margin values.
* **getInnerHeight()** - returns the height of the chart, less the top and bottom margin values.
* **getLayerOrganizer()** - returns the charts internal layer organizer.
* **getRootG()** - returns a d3 selection that is the root <g> element, to which you will append the rest of the chart elements.
* **getSvg()** - returns a d3 selection that is the charts <svg> element.

### Getter/Setter functions

If a value is passed these functions set the specified interval variable, otherwise these functions return the current value for that variable.

* **data([data array])** -
* **options([options object])** -
* **margin([margin object])** -
* **offset([?])** -
* **width([chart-width number])** -
* **height([chart-height number])** -
* **dimension([chart-dimensions array])** -
* **autoResize([auto-resize boolean])** -
* **autoResizeDetection([auto-resize-method string])** -
* **autoResizeToAspectRatio()** -

### Other functions

hasData: hasData,
hasNonZeroArea: hasNonZeroArea,
mixin: mixin,
resizeToFitContainer: resizeToFitContainer,
resizeToAspectRatio: resizeToAspectRatio
