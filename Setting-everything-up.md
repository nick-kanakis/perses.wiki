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
It is recommended to use the provided [install.sh](https://github.com/nicolasmanic/perses/blob/master/install_perses.sh) to automate the setup of Perses at each pod. Here is an example of what you need to add: 

1. Add [install.sh](https://github.com/nicolasmanic/perses/blob/master/install_perses.sh) in your Chart.
2. Add the script at the `configmap.yaml`:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: applicaiton-config-files
data:
  install_perses.sh: {{ .Files.Get "files/install_perses.sh" | quote }}
```
3. At the `deploynent.yaml` create a new `postStart` hook:
```yaml
lifecycle:
   postStart:
      exec:
         command: ["/bin/sh", "-c", "cp /etc/my_application/install_perses.sh /opt/my_application/install_perses.sh; chmod +x /opt/my_application/install_perses.sh; /opt/my_applciation/install_perses.sh {{ .Values.perses.tag }} {{ .Values.perses.keyword }}"]
```
4. At the `deployment.yaml` add the `configMap : 
```yaml
sources:
   - configMap:
      name: applicaiton-config-files
         items:
            - key: install_perses.sh
              path: install_perses.sh
```
5. At the `deployment.yaml` you should add the java options to expose a JMX port as described above.
6. (Optionally) You can externalize the values at the `values.yaml`:
```yaml
perses:
  tag: 0.9.0-jdk9
  keyword: my-application
```
7. Finally, you need to expose the JMX port as described earlier.

# Local
To connect to a locally running application, you need to provide the **application name** **OR** **application PID**.
