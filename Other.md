# How to hide server IP & port in logs?

JDLogger logs contain the IP address and port of the server, for which the plugin makes a request to https://checkip.amazonaws.com/

If you want to hide IP & Port from .log files and disable sending IP requests, add this to the launch command:

`-DJDLogger.NoIP=true`


For example:

`java -Xms128M -Xmx6144M -Dterminal.jline=false -Dterminal.ansi=true -DJDLogger.NoIP=true -jar server.jar`