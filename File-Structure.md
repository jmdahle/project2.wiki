#### Root directory
* server.js - 
    * requires npm packages
    * allows Sequelize to create tables from models
    * listens to requests to the application on an IP address and PORT
    * defines static routes
    * includes routes to connect requests to resources and serve responses
#### config
* config.js - database configuration file. includes local config
#### models
* index.js - used by Sequelize
* MODELNAME.js - a separate model file for each database table
#### node_modules
* a bunch of node packages; can be included in .gitignore file
#### public - a static route defined in server.js
* assets/css - directory with client-available css files
* assets/js - directory with client-available js files
#### routes
* apiRoutes.js - route handling for data requests (return JSON)
* htmlRoutes.js - routes for handling page requests (return HTML)
#### views - 
* *.handlebars templates (are included in {{{body}}} of main.handlebars)
* layouts subdirectory with main.handlebars document template