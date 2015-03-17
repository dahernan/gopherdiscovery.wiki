## Survey Heartbeat
The Server, uses a socket with nanomsg survey, to emit a heartbeat, and collect the responses from the clients

![](https://docs.google.com/drawings/d/1XvKaxDBhWLeOoQHiofWJNAvo1139i_3Z9NCUDZJCJ8c/pub?w=960&h=720)

## Server Pub/Sub
The Server, uses another socket with nanomsg pub/sub, to publish the state of the discovery, the clients could be ClientSubscribers (they count as a clients and also are subscribers of the changes) or the can be pure Suscribers.

![](https://docs.google.com/drawings/d/14vcCmiCFywml5P9ApN76hRbcb7B_PkzSo6XUoOAMcRg/pub?w=960&h=720)