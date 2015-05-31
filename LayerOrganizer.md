> [Wiki](Home) ▸ [[API Reference]] ▸ **LayerOrganizer**

## d3Kit.LayerOrganizer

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
layers.get('highlight.cursor'); // a d3 selection of <g class="cursor-layer"></g>
```

#### Functions

* new d3Kit.LayerOrganizer() - construct a layer organizer for the specified container
* layers.create(...) - create layers of ```<g>``` within the container
* layers.get(name) - get a layer by name
* layers.has(name) - check if there is a layer with specified name