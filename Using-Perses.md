## Create a Connection
![Create a Connection](https://i.imgur.com/3K1ClRn.png)

Perses only allow 1 connection per time, so, you need to choose between **local** or **remotely**.

### Search the Methods
You have 2 options when searching for the target method that you want to inject the failure/latency.

- Only fill the **Classpath**.
  - Perses will get all methods of the class that you filled.
- Fill **Method Name**
  - Perses will get only the method that you filled.
  
![Search Methods](https://i.imgur.com/bAFotxU.png)

### Inject Failure
To inject a failure, you need to fill which **exception** you want to inject and the **rate***.

### Inject Latency
To inject a failure, you need to fill the **latency** (milliseconds) you want to inject and the **rate***.

****Note**: The rate value is between 0 and 1 (default), so if you choose 0.5 there is 50% change each time the method is executed
that the selected attack will be triggered*

### Restore
To restore the default behavior of the method, you can click on the button called **Restore**.

![Inject](https://i.imgur.com/nydkpwj.png)
