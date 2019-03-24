characteristics of Messaging
1. Autonomous
2. Messaging
3. Can be reliable
4. Can be Durable
5. Routing
6. Messaging formats
7. Recipient pull messages from queue 

AMQP: Advanced messaging queue protocol developed by JP Morgon and IMatix. This is the open standard protocol for messaging. Its a Wire level protocol like http. Vendor agnostic protocol for messaging system.
Key concepts in AMQP:
1. Messaging Broker :This is the centralized messaging server, which applications would connect to to begin using AMQP.
2. Exchanges: Topic,Headers,Direct,Fan-out(push message to exchange and create copies of messages in different queues which is picked up by different applications)
3. Queues:First in first out , available in memory or disk.
5. Bindings : its a rule which connect exchange with a queue and determines which message in an exchange will be forwarded to an appropriate queue.

<b>What is RabbitMQ?</b> : it is an AMQP message broker.open source build upon Erlang programming technologies. Erlang comes from history in telecom systems ,offers super fast performance and reliability. supports 0-8,0-9,1.0 via a beta version.
<b>Features:</b> 
1. Message broker : AMPQ 0.8 and 0.9
2. Client libraries & community libraries: .net/WCF,java,python,ruby,spring.
3.Protocol gateways: http,smtp,xmpp,stomp

<b>Operation Features:</b>
1. High availability ; through mirroring
2. Clustering :nodes can also be clustered to support scale out scenarios
3. management : management plugin for http api, web api, command line tool
3.Security: virtual hosts,authentication and permissions.

Installation:
1. www.rabbitmq.com => installation => windows section=> Erlang windows binary file = > R1601 windows binary  file. After downloading files install it with its default settings.
2. install rabbitmq server from www.rabbitmq.com and install with default settings.
3. run command tool of rabbit mq to see the status. 
sbin>rabbitmqctl start
4. Set up web interface for rabbitmq:
sbin>rabbitmq -plugins enable rabbitmq_management
sbin>rabbitmqctl stop
sbin>rabbitmq-service start
browser =>localhost:15672 (username:admin,password:admin)

<b>Command line tools</b>
1. rabbitmqctl: This tool can be used for cluster management,applicaltion management,user management and checking the status of the server. ex : stop, reset,start-app,stop-app,various user managment.
2. rabbitmq-service: used for rabbit mq service itself. start,stop,install

<b\>Communicating rabbit mq via .net</b>
API Types:
1. .net library.
2. WCF Binding

Withing the .NET management API there are key concepts ;
1. Iconneciton : represents the connection to rabbitmq using AMQP.
2. IModel :This represents a channel to the AMQP server so that you can do actions like creating a queue and sending a message, amongst other things. 
3. ConnectionFactory :The third one is a ConnectionFactory, which is used to construct the IConnection object.
4. QueueingBasicConsumer: this is the most common way you would receive messages from a queue. 
5. Protocol: Finally there's protocols, and this allows you to choose which version of AMQP that you'd like to use. 

There are two ways to create queues and exchanges:
1. Run-time : code driven = > c#
The first one is at runtime where you can have a code-driven technique where your runtime code would actually set up a new queue or exchange of the binding between those. 
2. Deploy Time : Admin Driven = > By Hand or PowerShell.
The second approach is a deployment time where an administrator would create a queue or exchange by hand through something like the administration console, or alternatively through scripting approaches such as PowerShell. 

Web Admin Console to create exchanges and queues in rabbitmq:
1. localhost:15672 =>login : username :guest,password : guest.
2. Create fan-out type of exchange.
3. Create new queue. Create binding pointing newly created exchange.
4. Publish message from exchange. write "hello".
5. go to Queue tab=>display 1 msg.
6. Queue=>get message

Dynamically create exchanges and queues in rabbitmq:
Create new .net console application:
1. references => manage nuget packages=> updates = > insntall rabbitmq.client
2. var connectionfactory=new rabbitmq.client.ConnectionFatory(){username="guest",password="guest",host:"localhost"};
   var connection=connectionFatory.CreateConnection();
   var model=connection.Createmodel();
   model.QueueDeclare("MyQueue",true,false,false,null);--Queue will disapper once rabbitmq server restart as durable property is to false.
   model.ExchangeDeclare("MyExchange",ExchangeType.Topic);
   model.QueueBinding("MyQueue","myExchange","cars");
   var properties=model.CreateBasicProperties();
   properties.SetPersistence(false); --message will disappear once rabbitmq server restart.
   byte[] messageBuffer=Encoding.Default.GetBytes("this is my message");
   model.BasicPublish(ExchangeName,QueueName,properties,messageBuffer);

Queue Persistence:
1. Durable :Saved to disk,Message still alive after server restart,performance overhead.
2. Non Durable: message only held in memory,message disappears after server restart, better performance

<b> Message Exchange Pattern</b>
1. One Way messaging : 
   Overview : message will be sent by sender to message borker of rabbitmq. message is processed by receiver.
   Characteristics: Exchange="default Exchange", Routing key="Queue to send to"
   
RabbitConsumer:
   
constructor:
   model.BasicQos(0,1,false); //  BasicQos (Basic quality of service) method, basically the set of parameters is specifying to the RabbitMQ model that we only require one message at a time and we don't want to be sent any additional messages until we're finished processing this one. With the model object it's possible to process messages in batches)
   
start;
   var consumer=new QueueingBasicConsumer(model);
   model.BasicConsume(QueueName,false,consumer); // we dont want to autoacknowedge the messages.
   while(Enabled){
    var deliveryArg=(BasicDeliveryArgs)consumer.queue.Dequeue(); // will wait until we get message.
    var message=Encoding.Default.GetString(deliveryArgs.Body);
    model.BasicAck(deliveryArgs.DeliveryTag,false);
  }
2. Worker queue :
3. publish Subscribe
4. RPC
