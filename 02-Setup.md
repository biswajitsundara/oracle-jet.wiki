## Setup the Project 
### 1. Install the Oject CLI
`npm -g install @oracle/ojet-cli`

### 2. Create a OJET project
`ojet create MyApp --template=navdrawer`
<br>note: some other templates are : navbar, basic, blank

### 3. launch the app
`ojet serve`
<br>It will open the app at this url http://localhost:8000/

## Edit The Configurations
### 1. Change App Name
`MyApp\src\js\appController.js`
<br>this.appName = ko.observable("Bis Bank");

### 2. Change the userLogin
this.userLogin = ko.observable("biswajit.sundara@bisbank.com");