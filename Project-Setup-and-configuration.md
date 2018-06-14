The following steps must be followed in order to run and develop for Webble World 3.0 Core Platform

(**NOTE:** If you just want to create Webbles and Webble Templates you do **NOT** need any of these, just go to Webble World 3.0 Online and start developing. This is for Core Platform and Server Side ONLY.)

The text below is deprecated and sort of out of date and should not be followed, instead go to this link:

[Webble World Server Setup](https://github.com/truemrwalker/wblwrld3/blob/master/serverside/README.md)

...and follow the instructions there

::::::::::::::::::::::::::::::::::::::::::::::::
===DEPRECATED TEXT BELOW! DO NOT READ ANY FURTHER!!
::::::::::::::::::::::::::::::::::::::::::::::::

Installation of Essential Programs
===================================

1. Git Version Control [(Download)](http://git-scm.com/downloads)
2. Node.js [(Download)](http://nodejs.org/)
3. MongoDB [(Download)](http://www.mongodb.org/downloads)
    * [Instructions and service installation](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-windows/)

Server-side Application Setup
==============================

1. Install essential node.js modules

        npm install
        npm update

2. Start the mongodb server

        mongod --dbpath /path/to/database

3. Create the wblwrld3 database and its principal user

        mongo.exe
        use wblwrld3;
        db.addUser({ user: "webbler", pwd: "CE71767C9CFA", roles: [ "readWrite", "dbAdmin" ] });

4. Run the application web server

        cd /path/to/project
        node serverside/web-server.js --deployment bootstrap


5. Run the application web server

        cd /path/to/project
        node serverside/web-server.js

Client-side Application Setup
==============================

1. Install essential node.js modules for client-side application

        npm install -g yo
        npm install -g generator-angular

2. Install the essential packages for client-side application
        
        bower install

3. To run the application, just point your browser at  [http://localhost:7000/#/](http://localhost:7000/#/) and you should see Webble World 3.0 in its current form up and running

Optional Programs and Tools
============================

The Following applications are recommended for a more streamlined development process

1. WebStorm [(Download)](http://www.jetbrains.com/webstorm/)
2. RockMongo (DB Tool, [Download](http://rockmongo.com/downloads))
