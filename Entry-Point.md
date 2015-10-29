> [Wiki](Home) ▸ **Entry Point**

# Entry Point (React3)

` var React3 = require('react-three-renderer') `

React3 is a regular React Component that places a canvas on the page.

When React3 is mounted, it initializes a THREE.js webgl renderer.

Afterwards, it repeatedly requests animation frames from the browser.

Every frame it re-renders the whole scene.

The renderer properties are configured through a [&lt;react3&gt;](react3) component.

All of the attributes are passed to [&lt;react3&gt;](react3).

## Additional Attributes:
### canvasStyle
``` any ``` The style properties to be passed onto the canvas.

## Static functions
### React3.findTHREEObject
Similar to [ReactDOM.findDOMNode](https://facebook.github.io/react/docs/top-level-api.html#reactdom.finddomnode).

Finds a THREE.js object from a mounted component.

You are encouraged to use [refs](https://facebook.github.io/react/docs/more-about-refs.html) instead.

### React3.eventDispatcher
**Advanced usage**. Used to dispatch events. Undocumented for now.
