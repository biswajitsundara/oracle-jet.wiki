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