## Require.js
* RequireJS is a JavaScript file and module loader. 
* JET delegates the loading of files to `Require.js`
* It helps us to build modules (Asynchronous Module Definition)
* And the lazy loading of the modules improves the speed of the application.
* Go to `src\index.html` file, it uses `require.js` & `main.js`
* The `main.js` is the entry point to the application
* It has a Require.js constructor with all the modules to start with
* The main.js application is like the public static main method of Java
* The main.js file has the require block
* The module js files use the define block.
* Configuration block is found at the top of `main.js` file
* Main.js is the central location for listing libraries
* We need to build the project to see the the referenced libraries.
* Do npm build or ojet serve. It will create a folder `src\web`
* Then view the library files `web\js\libs`
* Ref - https://www.youtube.com/watch?v=cSy6_tNNZsE