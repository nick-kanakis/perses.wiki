# Remote
To connect to a remote application, you will need to expose a JMX port and create a connection using the **host** and the exposed **jmx port**.

## How to expose a JMX port?
To expose a JMX port you need to add the following JVM parameters:
```properties
-Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=<JMX_PORT> -Dcom.sun.management.jmxremote.rmi.port=<JMX_PORT> -Dcom.sun.management.jmxremote.local.only=false -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false
```

## Docker
If the target app is running inside a container, you will need to load the agent inside the target jvm. This [script](https://github.com/nicolasmanic/perses/blob/master/install_perses.sh) can automate this step, you just need to provide 2 arguments, the tag of Perses version you want to use eg: `0.9.0-jdk12` and the target application name.

```shell
install_perses.sh 0.9.0-jdk12 myApp
```

## Kubernetes
If your application is running in a kubernetes cluster, you need also to change your **service.yaml** to expose the chosen JMX port.
```yaml
spec:
  ports:
    ...
    - port: <JMX-PORT>
      targetPort: <JMX-PORT>
      protocol: TCP
      name: <YOUR-SERVICE-NAME>-jmx
``` 

# Local
To connect to a locally running application, you need to provide the **application name** **OR** **application PID**.
