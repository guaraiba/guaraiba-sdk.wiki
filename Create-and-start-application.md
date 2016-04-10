1. Generate new guaraiba server application.

    **Interactive mode:**
    
    ```shell
    guaraiba new-app
    ```
    
    **Quiet mode:**
    
    ```shell
    guaraiba new-app name=myapp namespace=myapp.test
    guaraiba new-app n=myapp ns=myapp.test
    ```

3.  The created application implements the data model on a SQLite database so you should install globally
    **sqlite3** module or turn off databese default scheme, with removing in class **myApp.Configuration** the line
    ``this.registerDBSchema (myApp.schemas.Default. getInstance ());``

    ```shell
    npm install -g sqlite3
    ```
    
    > You can use another database manager changing the data connection on **myApp.schemas.Default**.

4.  The created application implements demo actions using the JasperReport template engine to generate outs in
    pdf, docx, otd, xlsx and others formats. So it is necessary to install the java module of NodeJS.

    ```shell
    npm install -g java
    ```

5.  Change to directory of new application and compile the project with one of the following options.

    **To build in develop mode, run one of the following command:**

    ```shell
    jake build:dev
    ```

    ```shell
    python generate.py
    ```

    **To build in production mode, run one of the following command:**

    ```shell
    jake build:prod
    ```

    ```shell
    python generate.py build
    ```

    > You can view the list of available tasks by running the command **jake**, **jake -T** or
      **node source/script/myapp-server.js**.

6.  Run application with one of the following options.

    ```shell
    jake start
    ```

    ```shell
    node source/script/myapp-server.js start
    ```

7.  To see demo open this URL [https://127.0.0.1:3002](https://127.0.0.1:3002) in browser.

### See also:
* [Application file system](Application file system)
* [Model-View-Controller](MVC)