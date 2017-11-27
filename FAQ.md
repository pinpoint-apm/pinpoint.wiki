For any other questions, please use the [user group](https://groups.google.com/forum/#!forum/pinpoint_user)

#### How do I get to the call stack view?
Click on a server node, which will populate the scatter chart on the right. This chart shows all the succeeded/failed requests that went through the server. If there are any requests that spikes your interest, simply **drag on the scatter chart** to select them. This will bring up the call stack view containing the requests you've selected.

#### How do I change agent's log level?
You can change the log level by modifying the agent's *log4j.xml* located in *PINPOINT_AGENT/lib* directory.

#### Request count in the Scatter chart is different from the ones in Response Summary chart. Why is this?
The scatter chart data have 1 second granularity, so the request count here can be differentiated in 1 second interval.
The server map, response summary, and load chart data on the other hand, are stored in 1 minute granularity (the collector aggregates these in memory and flushes them every minute due to performance reasons).

So for example, if the data is queried for 10:00:30 to 10:05:30, the scatter chart will show the request count between 10:00:30 and 10:05:30, whereas the server map, response summary, and load chart will show the request count between 10:00:00 and 10:05:59.

#### How do I delete application name and/or agent id from hbase?
Application names and agent ids, once registered, stays in hbase until their TTL expires (default 1 year).
You may however delete them proactively using [admin APIs](../blob/master/web/src/main/java/com/navercorp/pinpoint/web/controller/AdminController.java) once they are no longer used.
* Remove application name - `/admin/removeApplicationName.pinpoint?applicationName=$APPLICATION_NAME&password=$PASSWORD`
* Remove agent id - `/admin/removeAgentId.pinpoint?applicationName=$APPLICATION_NAME&agentId=$AGENT_ID&password=$PASSWORD`
Note that the value for the password parameter is what you defined `admin.password` property in *pinpoint-web.properties*. Leaving this blank will allow you to call admin APIs without the password parameter.

#### Hbase is taking up too much space, which data should I delete first?
Hbase is very scalable so you can always add more region servers if you're running out of space. Shortening the TTL values, especially for **AgentStatV2** and **TraceV2**, can also help (though you might have to wait for a major compaction before space is reclaimed).

However, if you **must** make space asap, data in **AgentStatV2** and **TraceV2** tables are probably the safest to delete. You will lose agent stat data (inspector view) and call stack data (transaction view), but deleting these will not break anything.

Note that deleting ***MetaData** tables will result in **-METADATA-NOT-FOUND* being displayed in the call stack and the only way to "fix" this is to restart all the agents, so it is generally a good idea to leave these tables alone.

#### My custom jar application is not being traced. Help!
Pinpoint agent needs an entry point to start off a new trace for a transaction. This is usually done by various WAS plugins (such as Tomcat, Jetty, etc) in which a new trace is started when they receive a rpc request.
For custom jar applications, you will need to set this manually as the agent will not have any knowledge of when and where to start a new trace.
You can set this by configuring `profiler.entrypoint` in *pinpoint.config* file.

#### Building is failing after the new release. Help!
Please remember to run the command `mvn clean verify -Dmaven.test.skip=true` if you've used a previous version before.

#### How to set java runtime option when using atlassian OSGi
`-Datlassian.org.osgi.framework.bootdelegation=sun.,com.sun.,com.navercorp.*,org.apache.xerces.*`

#### Why do I see UI send requests to http://www.google-analytics.com/collect?
The web module has google analytics attached that tracks the number and the order of button clicks in the server map, transaction list, and the inspector view.  
This data is used to better understand how users interact with the Web UI which gives us valuable information in improving Pinpoint Web's user experience. To disable this for any reason, set the following option to false in pinpoint-web.properties for your web instance.
```
config.sendUsage=false
```