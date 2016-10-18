For any other questions, please use the [user group](https://groups.google.com/forum/#!forum/pinpoint_user)

**1. How do I get to the call stack view?**  
Click on a server node, which will populate the scatter chart on the right. This chart shows all the succeeded/failed requests that went through the server. If there are any requests that spikes your interest, simply **drag on the scatter chart** to select them. This will bring up the call stack view containing the requests you've selected.

**2. Building is failing after the new release. Help!**  
Please remember to run the command `mvn clean verify -Dmaven.test.skip=true` if you've used a previous version before.

**3. How to set java runtime option when using atlassian OSGi**  
`-Datlassian.org.osgi.framework.bootdelegation=sun.,com.sun.,com.navercorp.*,org.apache.xerces.*`

**4. Why do I see UI send requests to http://www.google-analytics.com/collect?**  
The web module has google analytics attached that tracks the number and the order of button clicks in the server map, transaction list, and the inspector view.  
This data is used to better understand how users interact with the Web UI which gives us valuable information in improving Pinpoint Web's user experience. To disable this for any reason, set the following option to false in pinpoint-web.properties for your web instance.
```
config.sendUsage=false
```