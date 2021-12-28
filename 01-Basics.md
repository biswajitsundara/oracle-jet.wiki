Oracle JavaScript Extension Toolkit (Oracle JET) is an open source web development framework
* Follows `Composite Component Architecture`
* Built in components are available and we just need to use in our application
* Web development becomes faster and stable
* Preferred for building enterprise web applications.
* It supports all devices - Desktops, Laptops, Mobiles, IPads.

## The Philosophy
* JET doesn't choose newest technology. 
* It chooses stable and reliable technology over latest.
* JET is not another new java script library, tool
* It uses all the different libraries and gives us a framework with built in components.

## Reference
* https://www.oracle.com/webfolder/technetwork/jet/jetCookbook.html
* https://www.oracle.com/webfolder/technetwork/jet/index.html
* https://github.com/oracle/oraclejet

## Underlying Technologies
OJET uses different technologies to offer a stable and user friendly framework.
* Require.js
* Knockout.js
* Jquery
* Cordova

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

## Knockout.js
* Knockout.js specializes in binding data between the view (HTML) & view model (java script)
* This is called two-way data binding
* MVVM Model
<pre>
View - (HTML+ Declarative bindings) 
            ^  
            |
         automatic
            | 
            v
View Model (Java script+Observables)
            ^
            |
       Ajax/form posts
            |
            v    
Model (any server side technology) 
</pre>
* Knock out observable updates the HTML/Java script variable whenever anything is changed. 

