Configuration data is reported into `.ini` files in the `dashboard_frontend/conf` folder

The environment.ini file indicate which environment is running (dev, test, prod) and states which parameter to get from the other ini files. 

`enviroment.ini` for development environment:

    fileDesc = "Environment"
    customForm = "true"
    fileDeletable = "false"
    environment[desc] = "Environment"
    environment[value] = "dev"


