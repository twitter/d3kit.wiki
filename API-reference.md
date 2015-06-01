> [Wiki](Home) ▸ **API Reference**

## d3Kit.Skeleton

#### Getter functions

* [skeleton.getCustomEventNames](Skeleton#getCustomEventNames) - returns the names of custom events that this skeleton can dispatch.
* [skeleton.getDispatcher](Skeleton#getDispatcher) - returns the skeleton's internal event dispatcher.
* [skeleton.getInnerWidth](Skeleton#getInnerWidth) - returns the width of the skeleton without margin.
* [skeleton.getInnerHeight](Skeleton#getInnerHeight) - returns the height of the skeleton without margin.
* [skeleton.getLayerOrganizer](Skeleton#getLayerOrganizer) - returns the skeleton's LayerOrganizer.
* [skeleton.getRootG](Skeleton#getRootG) - returns the skeleton's root ```<g>``` element.
* [skeleton.getSvg](Skeleton#getSvg) - returns the skeleton's ```<svg>``` element.

#### Getter/Setter functions

If a value is passed these functions set the specified interval variable, otherwise these functions return the current value for that variable.

* skeleton.data([data array])** -
* skeleton.options([options object]) -
* skeleton.margin([margin object]) -
* skeleton.offset([?]) -
* skeleton.width([chart-width number]) -
* skeleton.height([chart-height number]) -
* skeleton.dimension([chart-dimensions array]) -
* skeleton.autoResize([auto-resize boolean]) -
* skeleton.autoResizeDetection([auto-resize-method string]) -
* skeleton.autoResizeToAspectRatio() -

#### Other functions

* skeleton.hasData - simple check if skeleton has data
* skeleton.hasNonZeroArea - check skeleton dimension if the total area is more than zero
* skeleton.mixin - add new functions to the skeleton object
* skeleton.resizeToFitContainer: resize the ```<svg>``` to fit its container
* skeleton.resizeToAspectRatio: resize the ```<svg>``` to meet specified aspect ratio

## d3Kit.LayerOrganizer

* [new d3Kit.LayerOrganizer](LayerOrganizer#constructor) - construct a layer organizer for the specified container
* [layers.create](LayerOrganizer#create) - create layers of ```<g>``` within the container
* [layers.get](LayerOrganizer#get) - get a layer by name
* [layers.has](LayerOrganizer#has) - check if there is a layer with specified name