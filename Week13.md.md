## Thread

A thread web server is one that handles each request with a new thread, as opposed to handling each request with a new process. Multi-threading is more complex than concurrency with processes, so there's an increased risk of the web server crashing if one of its modules isn't working correctly.

![](https://github.com/WForU/sp110b/blob/master/Multi-threaded.png)

## Connect

Allow the Client to send messages to the Server, and disconnect once the connection is sent