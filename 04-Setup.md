## Setup the Project 
### 1. Install the Oject CLI
`npm -g install @oracle/ojet-cli`
<br>note: Always prefer to install it globally.

### 2. Create a OJET project
`ojet create MyApp --template=navdrawer`
<br>note: some other templates are : navbar, basic, blank

### 3. launch the app
`ojet serve`
<br>It will open the app at this url http://localhost:8000/

### 4. Install OJET Extension
In Visual Studio Code go to view -> Extensions -> Search for `Oracle JET Core` and install it


## JET Commands

| Description                                | Description                                |
| -----------                                | -----------                                |
| Check the oracle jet version               | ojet --version                             |
| To get help on commands                    | ojet help                                  |
| To get help on specific topic              | ojet help create                           |
| Open current running folder in VS code     | start .                                    |
| Launch the app in different port           | ojet serve --server-port=3001              |

## Edit The Configurations
### 1. Change App Name
`MyApp\src\js\appController.js`
<br>this.appName = ko.observable("Bis Bank");

### 2. Change the userLogin
`MyApp\src\js\appController.js`
<br>this.userLogin = ko.observable("biswajit.sundara@bisbank.com");

