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
2. IModel
3. ConnectionFactory
4. QueueingBasicConsumer
5. Protocol.





