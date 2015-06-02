> [Wiki](Home) ▸ [[API Reference]] ▸ **Helper**

## d3Kit.helper

These functions were originally collected from multiple places (jQuery, lodash, ...) for usage in d3Kit core library, but since they are also useful for building visualizations in general, we also expose them to the API.

<a name="debounce" href="Helper#debounce">#</a> d3Kit.helper.**debounce**(*fn*, *wait*, *immediate*)

Return a function, that, as long as it continues to be invoked, will not be triggered.
The function will be called after it stops being called for ```wait``` milliseconds.

If ```immediate``` is passed, trigger the function on the leading edge, instead of the trailing.

The output function can be called with .now() to execute immediately

```
var doSomething = d3Kit.helper.debounce(function(){...}, 10);
doSomething(params); // will debounce
doSomething.now(params); // will execute immediately
```