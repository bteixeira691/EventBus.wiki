To register the ApolloBus, you need to addRabbitMq(...). 
![https://github.com/bteixeira691/EventBus/blob/master/Samples/RabbitMQ/MicroserviceA/Startup.cs](Line 30). 

To add the configuration, you need to write in your appsetting the following code.

`"RabbitMQ": {
    "Config": {
      "HostName": "localhost",
      "UserName": "guest",
      "Password": "guest",
      "VirtualHost": "/",
      "Port": 5672
    },
    "ComplementaryConfig": {
      "Retry" :5,
      "QueueName": "QueueTest01",
      "BrokenName": "BrokenTest01"
    }
  }`

The object Config is the same object from the RabbitMq client give us -> [ConnectionFactory](https://github.com/rabbitmq/rabbitmq-dotnet-client/blob/main/projects/RabbitMQ.Client/client/api/ConnectionFactory.cs).

The object [ComplementaryConfig](https://github.com/bteixeira691/EventBus/blob/master/EventBus/RabbitMQ/ComplementaryConfig.cs), this object is just for configuration the retries and the name of the queue and broken.

