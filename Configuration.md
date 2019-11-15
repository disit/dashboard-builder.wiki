Configuration data is reported into `.ini` files in the `dashboard_frontend/conf` folder

The environment.ini file indicate which environment is running (dev, test, prod) and states which parameter to get from the other ini files. 

`enviroment.ini` for development environment:

    fileDesc = "Environment"
    customForm = "true"
    fileDeletable = "false"
    environment[desc] = "Environment"
    environment[value] = "dev"

the general.ini contains some general site configuration options:

    fileDesc = "General"
    customForm = "false"
    fileDeletable = "false"
    host[desc] = "Host"
    host[dev] = "localhost"
    host[test] = "localhost"
    host[prod] = "localhost"
    appUrl[desc] = "Application URL"
    appUrl[dev] = "http://localhost/dashboardsmartcity/dashboardManagerFixTemp/dashboardSmartCity"
    appUrl[test] = "http://localhost/dashboardSmartCity"
    appUrl[prod] = "http://www.mydashboard.com"
    appHost[desc] = "Application host"
    appHost[dev] = "localhost"
    appHost[test] = "localhost"
    appHost[prod] = "www.mydashboard.com"
    cacheControlMaxAge[desc] = "Browser cache control max age"
    cacheControlMaxAge[dev] = "1800"
    cacheControlMaxAge[test] = "1800"
    cacheControlMaxAge[prod] = "1800"
    sessionDuration[desc] = "Browser session duration(s)"
    sessionDuration[dev] = "28800"
    sessionDuration[test] = "3600"
    sessionDuration[prod] = "14400"
    crossWidgetDefaultLoadWaitTime[desc] = "Cross widget default load wait time"
    crossWidgetDefaultLoadWaitTime[dev] = "2250"
    crossWidgetDefaultLoadWaitTime[test] = "2250"
    crossWidgetDefaultLoadWaitTime[prod] = "2250"
    selectoWebDefaultLoadWaitTime[desc] = "Selector Web default load wait time"
    selectoWebDefaultLoadWaitTime[dev] = "100"
    selectoWebDefaultLoadWaitTime[test] = "200"
    selectoWebDefaultLoadWaitTime[prod] = "200"

the "host" value is used for the database connection, while the database.ini file contains specific info for database connection (username, password, dbname):

    fileDesc = "Database"
    customForm = "false"
    fileDeletable = "false"
    username[desc] = "Database username"
    username[dev] = "user"
    username[test] = "user"
    username[prod] = "user"
    password[desc] = "Database password"
    password[dev] = "password"
    password[test] = "password"
    password[prod] = "password"
    dbname[desc] = "Schema name"
    dbname[dev] = "Dashboard"
    dbname[test] = "Dashboard"
    dbname[prod] = "Dashboard"

Note: the dbname settings is almost useless and most query explicitly use the Dashboard database.
