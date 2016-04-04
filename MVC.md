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

Are [classes](http://manual.qooxdoo.org/current/pages/core/oo_introduction.html#classes) that [inherit](http://manual.qooxdoo.org/current/pages/core/oo_introduction.html#inheritance) from `guaraiba.orm.Record` and contain one property for each field existing on relation table.

**Example**: _**People**_ record in _**myapp/test/models/People.js**_ file.

```javascript
qx.Class.define("myproject.test.models.People", {
    extend: guaraiba.orm.Record,
    include: [guaraiba.orm.MTimestampRecord],

    statics: {
        tableName: "peoples"
    },

    properties: {
        id: {
            check: guaraiba.orm.DBSchema.Serial,
            nullable: true
        },

        name: {
            check: guaraiba.orm.DBSchema.String,
            nullable: false
        },

        age: {
            check: guaraiba.orm.DBSchema.Integer,
            nullable: false
        }
    },

    members: {}
});
```

### See also:
* [Controllers](Controllers)
* [Views](Views)
* [Routes](Routes)
* [Models](Models)
