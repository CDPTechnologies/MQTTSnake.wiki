# In CDP Studio
Once the project has been successfully opened, CDP Studio should look something like this.

![](https://github.com/CDPTechnologies/MQTTSnake/raw/master/Images/cdpstudio1.png)

Select to deploy on your network, this should be the same network as the one your phone will be connecting to later.

# MQTT Broker
Click and enter the MQTT Broker component. Make sure that the ListenAddress is "0.0.0.0", this will allow it to listen for MQTT clients on all its interfaces. We will connect to the broker using both the wireless network interface and the local interface "127.0.0.1".
![](https://github.com/CDPTechnologies/MQTTSnake/raw/master/Images/cdpstudio2.png)

# MQTT Client
In our Application we also have a MQTT Client that connects directly to the local interface "127.0.0.1". This MQTT Client is used by the snake game to listen in on the commands that we will send from our phone.
![](https://github.com/CDPTechnologies/MQTTSnake/raw/master/Images/cdpstudio3.png)

