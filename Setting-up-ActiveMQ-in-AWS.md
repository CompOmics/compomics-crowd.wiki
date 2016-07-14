## Setting up for Amazon Cloud Processing

Create an account on the AWS service (or log in with an existing one) and launch a new instance (we will use Linux for demonstrative purposes). You can find documentation on how to do this [here](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html#ec2-launch-instance_linux). A t2.micro might already be sufficient to host the ActiveMQ server. Another benefit is that this complies to the Amazon free-tier requirements.

----

## Set the security to accept TCP and HTTP

![Amazon Security Settings](https://cloud.githubusercontent.com/assets/13090873/16837020/1d254116-49c1-11e6-805f-f4a2f9b3b3c7.png)

![Amazon Security Settings](https://cloud.githubusercontent.com/assets/13090873/16837023/2197f04a-49c1-11e6-953a-a7b0d887c833.png)

----

## Download and unzip pladipus in the user.home folder of the amazon instance

```
    wget http://genesis.ugent.be/pladipus/download/pladipus.zip -P /home/ec2-user/
    unzip /home/ec2-user/pladipus.zip -d /home/ec2-user/
    rm -r /home/ec2-user/pladipus.zip
```

----

## Find the public and internal IP to set the bindings in activeMQ.xml 
![IP locations](https://cloud.githubusercontent.com/assets/13090873/16837161/da3fb8ee-49c1-11e6-89be-74077a6eda0e.png)

----

## Update the ActiveMQ properties as follows

* Locate the configuration file in the 'conf' folder of ActiveMQ. This can be found at `$USER_HOME/pladipus/activeMQ/apache-activemq-5.11.1/conf/activemq.xml`when using one of the Pladipus installation options

* Locate the following XML-entry in the config file:

```xml
<transportConnectors>
	<transportConnector name="openwire" uri="tcp://localhost:3389?jms.prefetchPolicy.queuePrefetch=1"/>
</transportConnectors>
```
* replace **3389** with **61616**
* replace **localhost** with the **private ip** of the amazon instance

* Locate the following XML-entry in the config file:

```xml
<managementContext>
	<managementContext connectorPort="1099" createConnector="true"/>
</managementContext> 
```

* Replace **1099** with **61617**

----

## Start the activeMQ server on your instance 

```
java -jar /home/ec2-user/pladipus/activeMQ/apache-activemq-5.11-SNAPSHOT/bin/activemq.jar start
```
**Note** it is possible that ec2-user is not applicable for your chosen amazon instance. This is based on the t2.micro instance.

You should see the following : 

![Example_Processing_Screen](https://cloud.githubusercontent.com/assets/13090873/16839336/cd1426fc-49ce-11e6-93ae-1c8f01cfd932.png)

----

## Test the connection using the public DNS

The server should now have started. The webconsole is available at the public DNS (port 8161).

![public DNS location](https://cloud.githubusercontent.com/assets/13090873/16837354/2dec0da2-49c3-11e6-81e7-653d775f8135.png)

for example : 

![Example Result](https://cloud.githubusercontent.com/assets/13090873/16837371/50011f2c-49c3-11e6-82f9-d23d22ea7c57.png)
