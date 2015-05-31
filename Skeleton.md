 > [Wiki](Home) ▸ [[API Reference]] ▸ **Skeleton**

## d3Kit.Skeleton

Skeleton provides the core **d3Kit** functionality.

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
