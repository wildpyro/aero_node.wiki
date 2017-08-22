Welcome to the aero_node wiki!

Basic configuration for getting going. Note that this is the default to make sequelize work with sqllite. You can swap out to one of the other supported drivers

### db_config
---
    username: 
    password: 
    dialect: sqlite
    database: absolute path to database file
    storage: absolute path to database file (required for sqllite)
    host:  ip of storage location (127.0.0.1)
    port: port to communicate on (3306)
    logging: whether you want to see logging in the console. Turn off for production (true|false)
    force: will drop the table before trying a sync. Turn off for production (true|false)
    timezone: +00:00
---    

### server_config
---
    port: port for express to launch on (3000)
    session: 
        secret: aero_node
        name: same of the app for session management
        resave: (true|false)
        saveUninitialized: (true|false)
        proxy: (true|false)
---