1. Edit/create if does not exist: `$CATALINA_HOME/bin/setenv.sh` to add the following line:
```properties
# allow remote application debug
JPDA_OPTS="-agentlib:jdwp=transport=dt_socket,address=<tomcat port>,server=y,suspend=n"
```
> NOTE: `<tomcat port>` is the port on which your tomcat is running (default: 8080)

2. In VSCode select `Debug > Add Configuration` from the menu; copy and paste the following in to the `launch.json` file that gets opened:

```json
    {
        "type": "java",
        "name": "WDK-Tomcat",
        "request": "attach",
        "hostName": "localhost",
        "port": 8081,
        "projectName": "niagads-website-model"
    }
```

3. Start the tomcat application in debug mode

```bash
sudo -u tomcat /opt/tomcat/85/bin/catalina.sh jpda start
``` 

> NOTE: The `sudo -u tomcat` may be optional depending on how your system is configured

4. In VSCode, select `Debug > Start Debugging` from the menu

