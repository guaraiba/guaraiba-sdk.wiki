This framework allows create web applications under the "**Model View Controller**" architectural pattern.

### Controllers:

Are [classes](http://manual.qooxdoo.org/current/pages/core/oo_introduction.html#classes) that [inherit](http://manual.qooxdoo.org/current/pages/core/oo_introduction.html#inheritance) from `guaraiba.Controller` and contain all action methods.

**Example**: _**Index**_ action of _**Demos**_ controller in _**myapp/test/controllers/Demos.js**_ file.

```javascript
qx.Class.define("myapp.test.controllers.Demos", {
    extend: guaraiba.Controller,
  
    members: {
        indexAction: function (request, response, params) {
            var data = {framework: 'Guaraiba', version: '1.0.0'};

            this.respond(data);
        },
    }
}
```

### Views:

Are templates written in any of fallowing formats [ejs](http://ejs.co), [handlebars](http://handlebarsjs.com), [jade](http://jade-lang.com/reference) and [jasper report](https://en.wikipedia.org/wiki/JasperReports). All template are locate in:

resource/**app-namespace**/views/**controller-name**/**action-name**.html.**engine**.

Where:

* **app-namespace** is a application namespace. (Ex: **myapp/test**)
* **controller-name** is name of controller class without namespace. (Ex: **Demos**)
* **action-name** is the name of action method. (Ex: **index**) 
* **engine** is the template type. (Ex: **ejs**, **hs**, **jade** or **jrxml**)

Example: resource/**myapp/test**/views/**Demos**/**index**.html.**ejs**.

```html
<h2>Hellow Word</h2>
<hr>
<p>Wellcome to first application of <%= framework %> version <%= version %></p>
```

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
    }
});
```

### See also:
* [API Controllers](http://yoandrypa.github.io/guaraiba/api/#guaraiba.Controller)
* [API ORM](http://yoandrypa.github.io/guaraiba/api/#guaraiba.orm)
* Template engines reference [ejs](http://ejs.co), [handlebars](http://handlebarsjs.com), [jade](http://jade-lang.com/reference) and [jasper report](https://en.wikipedia.org/wiki/JasperReports).
* [Routes](Routes)
