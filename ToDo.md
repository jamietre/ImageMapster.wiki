## Planned changes and work in progress

### Targeting Version 1.2.6

  * Break out code base into modules: core, tooltip, effects (zoom/resize), lists (bound list management) - mostly done in dev
  * Allow passing of arrays interchangeable with csv lists for keys

### Targeting Version 1.3

  * Allow changing to/from alternate image without rebinding
  * API to effects (fade in/out for tooltips and highlights) so they can easily be managed by the client code, e.g. with jQuery UI
  * Zoom to Area - in beta now in 1.2.5 - allow zooming the map to any area, or to an arbitrary location, possibly defined by an optional user-drag-crop area

  * Possible API change to make callback data structures consistent