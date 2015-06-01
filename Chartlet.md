> [Wiki](Home) ▸ [[API Reference]] ▸ **Chartlet**

## d3Kit.Chartlet

Chartlets provide a way to break large, often entangled, chart code into smaller, reusable components.  Chartlets can be constructed from other chartlets, or even recursively call themselves - see the Sierpinski example. Chartlets feature:

* d3 enter/update/exit semantics
* named properties, who's values can be specified in the calling context
* custom events, which can be handled in the calling context
* support for transitions and other asynchronous action
* ability to inherit properties from parent chartlets

### How chartlets typically work

Typically a chart, which is going to use a chartlet, uses the d3 enter/update/exit system to create and position a number of ```<g>``` elements in the normal way.  The chartlet is called on the selection of those ```<g>```s, and adds addition DOM elements to them.

### Creating a charlet:

Here is an example of a simple charlet which creates a ```<circle>``` element.  Internally it implements ```enter()```, ```update()```, and ```exit()``` functions, which are passed into the chartlet constructor.  Each of those functions is passed a selection to operate on and a ```done()``` callback function to call when any asynchronous activity has finished.  Internally the done method is debounced so it may be called multiple times as shown.  If you call ```done()``` directly, pass the ```selection``` into it as the first parameter.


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

Here

```

var radiusScale = d3.scale.linear().range([0, 50]);

var circles = new CircleChartlet()
    .property('radius', function(d, i) {return radiusScale(d.size);});

var data = [
  {size: 10},
  {size: 25},
  {size: 200},
  {size: 1000}
 ];

radiusScale.domain(d3.extent(data, function(d) {return d.size;}));




### Getter functions:

* **getDispatcher()** - Returns the chartlets's internal event dispatcher.
* **getCustomEvents()** - Returns the list of custom events passed to the chart constructor. {{NOTE: should rename this to getCustomEventNames}}

* **getPropertyValue(<property-name string>, [datum object], [index number])** - Returns the value of a named property.  An option datum and index may be specified.  
* **property(<property-name string>)** - Returns a function, which when called with a datum and index, will return the value for the name property.

* **inheritPropertyFrom()** - Returns
* **inheritPropertiesFrom()** - Returns
* **publishEventsTo()** - Returns

* **enter()** - Returns
* **update()** - Returns
* **exit()** - Returns
