The routes are define in the singleton [class](http://manual.qooxdoo.org/current/pages/core/oo_introduction.html#classes) **Router** that [inherit](http://manual.qooxdoo.org/current/pages/core/oo_introduction.html#inheritance) from [guaraiba.routes.Router](http://yoandrypa.github.io/guaraiba/api/#guaraiba.routes.Router).

Example:

```javascript
/**
 * Singleton instance class for define any route for application action.
 */
qx.Class.define("myapp.test.Router", {
    type: 'singleton',
    extend: guaraiba.routes.Router,

    members: {
        /**
         * Initialise the routes for any action.
         */
        init: function () {
            this.get('/').to(myapp.test.controllers.Demos, 'index', {format: '.html'});
            
            // BEGIN REGISTER RESOURCE ROUTERS. DON'T REMOVE OR CHANGE THIS COMMENTARY.
            this.resource(myproject.test.controllers.Peoples);
            // END REGISTER RESOURCE ROUTERS. DON'T REMOVE OR CHANGE THIS COMMENTARY.
        }
    }
});
```

> The block **RESOURCE ROUTERS** allow automatic register of resource generated with [task](Tasks) `jake generate:record`. 

### See also:

* [API Routes](http://yoandrypa.github.io/guaraiba/api/#guaraiba.routes).