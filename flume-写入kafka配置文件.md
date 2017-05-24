```
a.sources = r1
a.channels = c1
a.sinks = k1

# For each one of the sources, the type is defined
a.sources.r1.type = exec
a.sources.r1.command = tail -F test.log
a.sources.r1.logStdErr = true
a.sources.r1.interceptors = i1
a.sources.r1.interceptors.i1.type = regex_filter
a.sources.r1.interceptors.i1.regex = guanjianzi
a.sources.r1.channels = c1




# logger type sink
#a.sinks.k1.type = logger
#a.sinks.k1.channel = c1

#Kakfa type sink
a.sinks.k1.type = avro
a.sinks.k1.hostname = ip1
a.sinks.k1.port = 4545
a.sinks.k1.channel = c1


# Each channel's type is defined.
a.channels.c1.type = memory
a.channels.c1.capacity = 10000
a.channels.c1.transactionCapacity = 100
```
   
```
agent2.sources = r1
agent2.channels = c1
agent2.sinks = k1

# For each one of the sources, the type is defined
agent2.sources.r1.type = avro
agent2.sources.r1.bind = 0.0.0.0
agent2.sources.r1.port = 4545
agent2.sources.r1.logStdErr = true
agent2.sources.r1.channels = c1
agent2.sources.r1.selector.type = replicating



#Kakfa type sink
agent2.sinks.k1.type = org.apache.flume.sink.kafka.KafkaSink
#a.sinks.k1.kafka.bootstrap.servers = localhost:8092
agent2.sinks.k1.brokerList = ip1:port1,ip2:port2,ip3:port3
agent2.sinks.k1.topic = test
agent2.sinks.k1.batchSize = 50
agent2.sinks.k1.channel = c1

# Each channel's type is defined.
agent2.channels.c1.type = memory
agent2.channels.c1.capacity = 10000
agent2.channels.c1.transactionCapacity = 100
```