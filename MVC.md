This framework allows create web applications under the "**Model View Controller**" architectural pattern.

### Controllers:

Are [classes](http://manual.qooxdoo.org/current/pages/core/oo_introduction.html#classes) that [inherit](http://manual.qooxdoo.org/current/pages/core/oo_introduction.html#inheritance) from `guaraiba.Controller` and contain all action methods.

**Example**: _**Index**_ action of _**Demos**_ controller in _**myapp/test/controllers/Demos.js**_ file.

```javascript
qx.Class.define("myapp.test.controllers.Demos", {
    extend: guaraiba.Controller,
  
    members: {
        indexAction: function (request, response, params) {
            var data = [2, 4, 6, 8, 10];

            this.respond(data);
        },
    }
}
```

### Views:

Are templates written in any of fallowing formats [ejs](http://ejs.co), [handlebars](http://handlebarsjs.com), [jade](http://jade-lang.com/reference) and [jasper report](https://en.wikipedia.org/wiki/JasperReports).

### Models:

### See also:
* [Controllers](Controllers)
* [Views](Views)
* [Routes](Routes)
* [Models](Models)
