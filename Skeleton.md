 > [Wiki](Home) ▸ [[API Reference]] ▸ **Skeleton**

## d3Kit.Skeleton

Creating a skeleton does all the basic groundwork for you before creating any chart. By calling ```new d3Kit.Skeleton(element)``` (element is usually a ```<div>```), the following tasks are performed:

* Creates ```<svg>``` in side the ```element```
* Creates ```<g>``` within the ```<svg>``` using d3's [margin convention](http://bl.ocks.org/mbostock/3019563). This ```<g>``` is called the root ```<g>``` and can be accessed via skeleton.getRootG() function.
* Creates an event dispatcher using d3.dispatch for this skeleton.
* Provide function for setting the dimension, margin, etc.
* When auto-resize is enabled, will dispatch *resize* event when the container size changes.

### Getter functions

<a name="getCustomEventNames" href="Skeleton#getCustomEventNames">#</a> skeleton.**getCustomEventNames**()

Returns the list of custom events passed to the skeleton constructor.

<a name="getDispatcher" href="Skeleton#getDispatcher">#</a> skeleton.**getDispatcher**()

Returns the skeleton's event dispatcher. This dispatcher is d3.dispatch.

<a name="getInnerWidth" href="Skeleton#getInnerWidth">#</a> skeleton.**getInnerWidth**()

Returns the width of the skeleton, less the left and right margin values.

<a name="getInnerHeight" href="Skeleton#getInnerHeight">#</a> skeleton.**getInnerHeight**()

Returns the height of the skeleton, less the top and bottom margin values.

<a name="getLayerOrganizer" href="Skeleton#getLayerOrganizer">#</a> skeleton.**getLayerOrganizer**()

Returns the skeleton's internal layer organizer, which is a [d3Kit.LayerOrganizer](LayerOrganizer) that wraps the root ```<g>```.

<a name="getRootG" href="Skeleton#getRootG">#</a> skeleton.**getRootG**()

Returns a d3 selection that is the root ```<g>``` element, to which you will append the rest of the elements for your chart.

<a name="getSvg" href="Skeleton#getSvg">#</a> skeleton.**getSvg**()

Returns a d3 selection that is the skeleton's ```<svg>``` element.

### Getter/Setter functions

If a value is passed these functions set the specified interval variable, otherwise these functions return the current value for that variable.

* **data([data:Any])** -
* **options([options:Object])** -
* **margin([margin:Object])** -
* **offset([offset:Array])** -
* **width([value:Number])** -
* **height([value:Number])** -
* **dimension([dimension:Array])** -
* **autoResize([mode:String/Boolean])** -
* **autoResizeDetection([method:String])** -
* **autoResizeToAspectRatio([ratio:Number])** -

### Other functions

hasData: hasData,
hasNonZeroArea: hasNonZeroArea,
mixin: mixin,
resizeToFitContainer: resizeToFitContainer,
resizeToAspectRatio: resizeToAspectRatio
