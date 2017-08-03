All application class are in **source/class** directory and under application namespace.

![guaraiba-app-file-system](images/guaraiba-app-file-system.png)

### File: `class/myapp/Application.js`

This file contains the [Application](Class-Application) class that inherit from [guaraiba.Application](https://guaraiba.github.io/guaraiba-sdk/#guaraiba.Application). Which is the entry point of the Web application and is directly related to instances of classes [Configuration](Class-Configuration) and [Router](Class-Router).

### File: `class/myapp/Configuration.js`

This file contain the [Configuration](Class-Configuration) class that inherit from [guaraiba.Configuration](https://guaraiba.github.io/guaraiba-sdk/#guaraiba.Configuration). In this class are set the application settings and are registered database schemas.

### File: `class/myapp/Router.js`

This file contain the [Router](Class-Router) class that inherit from [guaraiba.Router](https://guaraiba.github.io/guaraiba-sdk/#guaraiba.Router). In this class are connected a URL path with each controller action.

### Directory: `class/myapp/schemas`

This directory contain all [database schemas](Class-DBSchema) class that inherit from [guaraiba.orm.DBSchema](https://guaraiba.github.io/guaraiba-sdk/#guaraiba.orm.DBSchema).

### Directory: `class/myapp/controllers`

This directory contain all [controllers](Class-Controller) classes that inherit from one of following class: 

* [guaraiba.Controller](https://guaraiba.github.io/guaraiba-sdk/#guaraiba.Controller)
* [guaraiba.controllers.RestModelController](https://guaraiba.github.io/guaraiba-sdk/#guaraiba.controllers.RestModelController)
* [guaraiba.controllers.RestTableController](https://guaraiba.github.io/guaraiba-sdk/#guaraiba.controllers.RestTableController)
* [guaraiba.controllers.AuthController](https://guaraiba.github.io/guaraiba-sdk/#guaraiba.controllers.AuthController)

### Directory: `class/myapp/models`

This directory contain all [records](Class-Record) classes that inherit from [guaraiba.orm.Record](https://guaraiba.github.io/guaraiba-sdk/#guaraiba.orm.Record).

### Directory: `class/myapp/helpers`

This directory contain all [helpers](Mixin Helpers) mixins class that implement the common helper methods to be include in some [controller](Class-Controller) class.

### Directory: `class/myapp/resource/public`

This directory contain all static resources as images, CSS, HTML or others static files. This files are accessible with this URL `http://127.0.0.1:3000/public/path-to-file`.

### Directory: `resource/myapp/layouts`

This directory contain all [layouts](Layouts) templates grouped by controller.

### Directory: `resource/myapp/views`

This directory contain all [views](Views) templates grouped by controller.

### Directory: `resource/myapp/data/fixtures`

This directory contain all [fixtures](Fixtures) files for each [record](Class-Record) class.

### Directory: `resource/myapp/data/migrations`

This directory contain all [migrations](Migrations) files to create database schema.
