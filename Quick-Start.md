# Usage:

Tacusci needs to be given the database username and password at run time.

Execution command:

java -jar tacuscivX.X.X.jar --username **username** --password **password**

Additional Option flags:

**--debug**

The debug option flag forces Tacusci to run in debug mode. This will result in the console output to include all debug messages. It also auto logs you in as the root admin account but only if you are viewing the pages locally/as localhost.

**--disable-debug-output**

The disable debug output option flag just allows you to run in debug mode but suppresses outputting all of the debug messages.

# Startup Behaviour:

When Tacusci has been executed for the first time it auto generates a tacusci.properties file with the required default setting values, it then uses these default values.

The default username password for the root admin account are:

Username: **admin_tacusci**

Password: **Password1234!**