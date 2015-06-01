> [Wiki](Home) ▸ [[API Reference]] ▸ **Chartlet**

## d3Kit.Chartlet

Chartlets provide a way to break large, often entangled, chart code into smaller, reusable components.  The [Circle Chartlet](http://bl.ocks.org/treboresque/0f01e42fb3c9268d7105) provides the most simple, stripped down, example. Chartlets can be constructed from other chartlets, or even recursively call themselves - see the [Sierpinski Chartlet](http://bl.ocks.org/treboresque/28476a3ae1297af52d95) example. Chartlets feature:

* d3 enter/update/exit semantics
* named properties, who's values can are specified in the calling context
* custom events, which can be handled in the calling context
* support for transitions and other asynchronous action
* ability to inherit properties from parent chartlets

### How chartlets typically work

Typically a chart, which is going to use a chartlet, uses the d3 enter/update/exit system to create and position a number of ```<g>``` elements in the normal way.  The chartlet is called on the selection of those ```<g>```s, and adds addition DOM elements to them.

### Creating a charlet:

The following is taken from the [Circle Chartlet](http://bl.ocks.org/treboresque/0f01e42fb3c9268d7105) example, which creates ```<circle>``` elements.  Internally it implements ```enter()```, ```update()```, and ```exit()``` functions, which are passed into the chartlet constructor.  Each of those functions is passed a selection to operate on and a ```done()``` callback function to call when any asynchronous activity has finished.  Internally the done method is debounced so it may be called multiple times as shown.  If you call ```done()``` directly, pass the ```selection``` into it as the first parameter.

```javascript
function CircleChartlet() {

  var events = ['circleClicked'];

  var chartlet = d3Kit.Chartlet(enter, update, exit, events);

  function enter(selection, done) {
    selection
      .append('circle')
      .attr('r', 0)
      .attr('fill', 'white')
      .on('click', chartlet.getDispatcher().circleClicked);

    done(selection);
  }

  function update(selection, done) {
    selection.select('circle')
      .transition()
      .attr('fill', chartlet.property('color'))
      .attr('r', chartlet.property('radius'))
      .each('end', done);
  }

  function exit(selection, done) {
    selection.select('circle')
      .transition()
      .attr('r', 0)
      .remove()
      .each('end', done);
  }

  return chartlet;
};
```

### Using a charlet:

The following paraphrases [Circle Chartlet](http://bl.ocks.org/treboresque/0f01e42fb3c9268d7105) to show how the chartlet might be used.  Note that the ```color``` and ```radius``` properties provide abstracted access to these values inside the chartlet.  The the chartlet's ```enter()```, ```update()```, and ```exit()``` methods are called during those phases the containing chart.

```javascript
var radiusScale = d3.scale.linear().range([10, 50]);
var colorScale = d3.scale.category20();

var circles = CircleChartlet()
  .property('radius', function(d, i) {return radiusScale(d.size);})
  .property('color', function(d, i) {return colorScale(i);});

var data = d3.range(20).map(function(i) {
  return {size: i, x: Math.random(), y: Math.random()};
});

var nodes = chart.getRootG().selectAll('g.node')
   .data(data);

// handle enter case

nodes.enter()
  .append('g')
  .classed('node', true)
  .call(circles.enter);

// handle exit case

nodes.exit()
  .call(circles.exit);

// handle update case

nodes
  .attr('transform', function(d) {return 'translate(' + [xScale(d.x), yScale(d.y)] + ')';})
  .call(circles.update);
```

### Getter functions:

<a name="getDispatcher" href="Chartlet#getDispatcher">#</a> chartlet.**getDispatcher()**

Returns the chartlets's internal event dispatcher.  This dispatcher is d3.dispatch.

<a name="getCustomEvents" href="Chartlet#getCustomEvents">#</a> chartlet.**getCustomEvents()**

Returns the list of custom events which a given chartlet might dispatch.

* **getPropertyValue(<property-name string>, [datum object], [index number])** - Returns the value of a named property.  An option datum and index may be specified.
* **property(<property-name string>)** - Returns a function, which when called with a datum and index, will return the value for the name property.

* **inheritPropertyFrom()** - Returns
* **inheritPropertiesFrom()** - Returns
* **publishEventsTo()** - Returns

* **enter()** - Returns
* **update()** - Returns
* **exit()** - Returns
