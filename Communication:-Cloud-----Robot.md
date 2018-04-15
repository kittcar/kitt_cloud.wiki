# Goal(s)
I want to enter a command from our web interface and the robot must execute that command immediately
***

### [Robot Web Tools](http://robotwebtools.org/tools.html)
Requirements: [rosbridge_server](http://wiki.ros.org/rosbridge_server) package  
Robot side: Launches a node that opens up a web socket for listening  
Web side: Allows you to publish, subscribe, and perform service calls  

Pros:
* ROS integration
* Minimal setup time
* Community support

Cons:
* Not ROS agnostic
* Exposed server ip in front end

### [Celery with RabbitMQ](http://docs.celeryproject.org/en/latest/index.html)
Web side: Backend integration with Django that puts commands/messages into the queue  
Robot side: Launch a node that consumes from the queue and handles the message according to the specified task  

Pros:
* Well documented, community support
* Fast - Can handle millions of tasks/minute
* Can create multiple queues and workers
* Customization for scheduling
* Easy logging, traceback

Cons:
* Initial setup will take longer/requires more steps compared to robot web tools
* Overkill - Don't really need to process that many tasks, concurrency handling, monitoring, scheduling, etc.

### [Zero MQ](http://zeromq.org)
Web side: Frontend connect/publish message to socket  
Robot side: Launch a node that opens up a socket to listen for messages  

Pros:
* Lightweight - Straight forward pub sub
* Easy to set up
* Fast handling when publishing to local subscribers

Cons:
* Missed messages if a previous socket message is being handled (I guess this can be changed if we send the message to a different node to handle after receiving the message)
* Socket crashes if overloaded with messages. Requires restart of the socket
* Exposed server ip in front end

Notes:
* We can always set up a proxy for exposed IP stuff or rewrite parts in the backend