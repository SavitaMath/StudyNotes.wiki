<b>characteristics of Messaging</b>
1. Autonomous
2. Messaging
3. Can be reliable
4. Can be Durable
5. Routing
6. Messaging formats
7. Recipient pull messages from queue 

**AMQP**: Advanced messaging queue protocol developed by JP Morgon and IMatix. This is the open standard protocol for messaging. Its a Wire level protocol like http. Vendor agnostic protocol for messaging system.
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

<b>Communicating rabbit mq via .net</b>
API Types:
1. .net library.
2. WCF Binding

Within the .NET management API there are key concepts ;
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
In this pattern, a message will be sent by the sender, however, there'll be many listeners listening to the same queue. From those listeners, they will implement a competing consumer pattern, which means only one listener will receive the message from the queue. This allows applications to scale out to be able to receive high volume of messages by having many processors processing that one queue upon which it'll receive messages. The characteristics of this pattern are that we'll use the default exchange, we'll use a routing key, which will specify the name of the queue we want the message to be sent to, we'll also have multiple applications listening on the same queue to receive messages. 
<b>Overview:</b>
Message is sent by sender.
One listener from many listener will get the message.
Listeners operate as listening competing consumers.
<b>Characteristics:</b>
Exchange="" (Default Exchange)
Routing Key=The queue to send to
Multiple competing consumers.

3. publish Subscribe : 
In this pattern a message will be sent from the client to an exchange. The exchange will have a number of queues bound to it and the exchange will place a copy of the message on each of those queues. Each queue will have a set of listener processes, which will compete to receive the message. The characteristics of this pattern are that the exchange will be a fan-out exchange. We'll send the message to an exchange with a specific name and the message will go to all queues that are bound to that exchange. 
<b>Overview</b>
A message is sent to an exchange.
The exchange copies the message to all bound queues.
Each queue will have a listener to process the message.

<b>Characteristics</b>
Exchange=message is sent to named exchange
Exchange Type=fan out
message goes to all queues bound to the exchange.
private Subscription _subscription;
start:
private delegate void ConsumerDelegate();
_subscription=new _subscription(model,QueueName,false);
var consumer=new ConsumerDelegate(poll);
consumer.Invoke();
private void poll(){
 var deliveryArg=_subscription.Next(); 
    var message=Encoding.Default.GetString(deliveryArgs.Body);
    _subscription.Ack(deliveryArg);
}

4. RPC:

<b>Overview</b>

1. The sender will start listening on a response queue.
2. message is sent to a queue which is default queue. message queue includes a response queue.
3. the receiver gets the message and replaces a response message on the queue.
4. the sender gets the response message.
<b>characteristics</b>
1. Exchange=Default exchange
2. Exchage type=N/A
3. Routing key=queue name
Sender constructor:
var responseQueuename=model.QueueDeclare().QueueName;
var correlationToken=Guid.NewGuid().toString();
var consumer=new QueningBasicConsumer(model);
model.consume(responseQueuename,true,consumer);
public void send(string msg,TimeSpan timeout){
var properties=model.CreateBasicProperties();
properties.ReplyTo=responseQueuename;
properties.CorelationId=correlationToken
byte[] messagebuffer=Encoding.Default.GetBytes(message);
var timeout=DateTime.Now+timeout;
model.BasicPublish("",QueueName,properties,messagebuffer);
while(DateTime.now<=timeout){
var deliveryArgs=(BasicDeliverEventArgs)consumer.queue.Dequeue();
if(deliveryArgs.BasicProperties!=null && deliveryArgs.BasicProperties.CorrelationId==correlationToken){
   var response=Encoding.Default.GetString(deliveryArgs.Body);
return response
}
throw new TimeOutException(@"response not returned !!");
}

Consumer:
 var consumer=new QueueingBasicConsumer(model);
   model.BasicConsume(QueueName,false,consumer); // we dont want to autoacknowedge the messages.
   while(Enabled){
    var deliveryArg=(BasicDeliveryArgs)consumer.queue.Dequeue(); // will wait until we get message.
    var message=Encoding.Default.GetString(deliveryArgs.Body);
    var replyproperties=model.createBasicProperties();
    replyProperties.CorrelationId=deliveryArgs.BasicProperties.CorrelationId;
    model.BasicPublish("",delivery.BasicProperties.replyTo,replyProperties,messagebuffer);
    model.BasicAck(deliveryArgs.DeliveryTag,false);
  }

**Messages can be send along with :**
a) **Routing Message:**
Overview: message sent to an exchange along with a routing key.
A copy of messages is sent to the queues which matches the routing key.
each queue have a receiver processing messages.

**Chracteristics:**
Exchange= message is sent to a named exchange.
Exchange type=direct
Routing Key=a piece of information which can direct messages.
messages will only goes to queues which match routing key.

**Rabbitmq server:**
model.ExchangeDeclare(exchangeName,ExchangeType.Direct,true);
model.QueueDeclare(QueueName1,true,fale,false,null)
model.QueueBind(QueueName1,ExchangeName,Routingkey1);
model.QueueDeclare(QueueName2,true,fale,false,null)
model.QueueBind(QueueName2,ExchangeName,Routingkey2);

**Client send message**
private void setupRabbitMQ(){
_connectionFactory=new ConnectionFactory(){
host="local",username=username,password=password}
if (string.IsNULLorEmpty(virtualHost)==false)
 __connectionFactory.virtyalHost=virtualhost
else
 _connectionFactory.port=port;
}
public void sendMessage(string msg,string routingkey){
var properties=model.CreateProperties();
properties.SetPersistence(true);
byte[] messagebuffer=Encoding.GetDefault.GetBytes(msg);
model.BasicPublish(ExchangeName,RoutingKey,properties,messagebuffer); //override method of BasicPublish
}
public void Dispose(){
if (connection!=null)
  connection.close();
if (model!=null && model.IsOpen)
  model.Abort();
__connectionFactory=null;
GC.SuppressFinalize(this);
}

Server receives message:
public void delegate ConsumerDelegate();
public void start(){
_subscription=new subscription(model,queueName,false);
var consumer=new ConsumerDelegate(Poll);
consumer.InvoKe();
}
private void Poll(){
  while(Enabled){
    var deliveryArg=subscription.Next(); // will wait until we get message.
    var message=Encoding.Default.GetString(deliveryArgs.Body);
    subscription.Ack(deliveryArg);
  }
}

**b ) TOPIC**
Overview: message sent to an exchange along with a routing key.
A copy of messages is sent to the queues which matche expression against the routing key.
each queue will be processed by receivers 

**Chracteristics:**
Exchange= message is sent to a named exchange.
Exchange type=Topic
Routing Key=a piece of information which can direct messages.
Routing key includes special characters. '*' can replace one word.# can replace 0 or more words.

**Rabbitmq server:**
model.ExchangeDeclare(exchangeName,ExchangeType.Topic,true);
model.QueueDeclare(QueueName1,true,false,false,null)
model.QueueBind(QueueName1,ExchangeName,"*.high.*");
model.QueueDeclare(QueueName2,true,false,false,null)
model.QueueBind(QueueName2,ExchangeName,"*.*.Coperate");
model.QueueDeclare(QueueName3,true,false,false,null)
model.QueueBind(QueueName3,ExchangeName,"*.medium.*");
model.QueueBind(QueueName3,ExchangeName,"Coperate.#");

similar code routingkey...just change exchangetype from routing key to topic.
