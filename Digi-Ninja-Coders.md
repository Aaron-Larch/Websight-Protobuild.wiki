Digi-Ninja Coders proudly presents the Websight-Protobuild wiki!
Building a network of JBoss WildFly servers. Error report.
While building the environment required to run the GitHub project Websight Protobuild  there are three recurring errors that seem to prevent the project from loading the first is this error: 
 
According to https://stackoverflow.com/questions/25403012/jboss-server-errorserver-already-running-on-localhost/25895762
The issue appears to happen because of proxy setting. To check to see if that’s the case do the following:
•	Open Command Prompt 
•	Type netstat -noa and hit Enter
•	Check the "PID" of process that uses your port
•	And type taskkill /PID "PID number" and hit Enter
If none of the process running on 8080 port and still you find this error then reason is proxy server is not bypass for local address.  However, the alternate solution is to change the server port number. This option will be explored in a later solution.

The second problem was:
10:33:44,633 WARN  [org.jboss.modules.define] (MSC service thread 1-2) Failed to define class JavaCallFile.SetNameServlet in Module "deployment.AaronsProtobuild.war" from Service Module Loader: java.lang.UnsupportedClassVersionError: Failed to link JavaCallFile/SetNameServlet (Module "deployment.AaronsProtobuild.war" from Service Module Loader): JavaCallFile/SetNameServlet has been compiled by a more recent version of the Java Runtime (class file version 55.0), this version of the Java Runtime only recognizes class file versions up to 52.0

10:33:44,645 WARN  [org.jboss.modules.define] (MSC service thread 1-2) Failed to define class JavaCallFile.FileSort in Module "deployment.AaronsProtobuild.war" from Service Module Loader: java.lang.UnsupportedClassVersionError: Failed to link JavaCallFile/FileSort (Module "deployment.AaronsProtobuild.war" from Service Module Loader): JavaCallFile/FileSort has been compiled by a more recent version of the Java Runtime (class file version 55.0), this version of the Java Runtime only recognizes class file versions up to 52.0

10:33:44,651 WARN  [org.jboss.modules.define] (MSC service thread 1-2) Failed to define class JavaCallFile.BuildRecord in Module "deployment.AaronsProtobuild.war" from Service Module Loader: java.lang.UnsupportedClassVersionError: Failed to link JavaCallFile/BuildRecord (Module "deployment.AaronsProtobuild.war" from Service Module Loader): JavaCallFile/BuildRecord has been compiled by a more recent version of the Java Runtime (class file version 55.0), this version of the Java Runtime only recognizes class file versions up to 52.0

10:33:44,782 ERROR [org.jboss.as.controller.management-operation] (Controller Boot Thread) WFLYCTL0013: Operation ("deploy") failed - address: ([("deployment" => "AaronsProtobuild.war")]) - failure description: {"WFLYCTL0080: Failed services" => {"jboss.deployment.unit.\"AaronsProtobuild.war\".POST_MODULE" => "WFLYSRV0153: Failed to process phase POST_MODULE of deployment \"AaronsProtobuild.war\"
    Caused by: java.lang.UnsupportedClassVersionError: Failed to link JavaCallFile/SetNameServlet (Module \"deployment.AaronsProtobuild.war\" from Service Module Loader): JavaCallFile/SetNameServlet has been compiled by a more recent version of the Java Runtime (class file version 55.0), this version of the Java Runtime only recognizes class file versions up to 52.0"}}
10:33:44,857 INFO  [org.jboss.as.server] (ServerService Thread Pool -- 44) WFLYSRV0010: Deployed "AaronsProtobuild.war" (runtime-name : "AaronsProtobuild.war")
10:33:44,859 INFO  [org.jboss.as.controller] (Controller Boot Thread) WFLYCTL0183: Service status report
WFLYCTL0186:   Services which failed to start:      service jboss.deployment.unit."AaronsProtobuild.war".POST_MODULE: WFLYSRV0153: Failed to process phase POST_MODULE of deployment "AaronsProtobuild.war"

10:33:44,915 INFO  [org.jboss.as.server] (Controller Boot Thread) WFLYSRV0212: Resuming server
10:33:44,923 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0060: Http management interface listening on http://127.0.0.1:10990/management
10:33:44,923 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0051: Admin console listening on http://127.0.0.1:10990
10:33:44,923 ERROR [org.jboss.as] (Controller Boot Thread) WFLYSRV0026: WildFly Full 17.0.0.Final (WildFly Core 9.0.1.Final) started (with errors) in 6451ms - Started 327 of 590 services (1 services failed or missing dependencies, 371 services are lazy, passive or on-demand)
If you preform a search on the line JavaCallFile/FileSort has been compiled by a more recent version of the Java Runtime (class file version 55.0), this version of the Java Runtime only recognizes class file versions up to 52.0 
According to this sight:
https://stackoverflow.com/questions/47457105/class-has-been-compiled-by-a-more-recent-version-of-the-java-environment

This error is caused by a build version error because the code requires a different version of Java runtime.  If recognized value is higher than the current you need to use the latest version. If the  recognized value is lower than the current value use a previous version.  Testing this theory proved to fix the Error.  The group is using Wildfly17 but if you change the Runtime to WildFly16 and it fixes the error.

The Final error I found Is
10:30:36,067 INFO  [org.jboss.as.server] (Controller Boot Thread) WFLYSRV0212: Resuming server
10:30:36,069 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0060: Http management interface listening on http://127.0.0.1:10990/management
10:30:36,070 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0051: Admin console listening on http://127.0.0.1:10990
10:30:36,070 ERROR [org.jboss.as] (Controller Boot Thread) WFLYSRV0026: WildFly Full 17.0.0.Final (WildFly Core 9.0.1.Final) started (with errors) in 6679ms - Started 327 of 590 services (1 services failed or missing dependencies, 371 services are lazy, passive or on-demand)
And
11:21:20,563 INFO  [org.jboss.as.ejb3] (MSC service thread 1-6) WFLYEJB0493: EJB subsystem suspension complete
11:21:20,680 INFO  [org.jboss.as.connector.subsystems.datasources] (MSC service thread 1-1) WFLYJCA0001: Bound data source [java:jboss/datasources/ExampleDS]
11:21:20,896 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-7) WFLYUT0006: Undertow HTTPS listener https listening on 127.0.0.1:8443
11:21:21,346 ERROR [org.jboss.as.controller.management-operation] (Controller Boot Thread) WFLYCTL0013: Operation ("add") failed - address: ([
    ("subsystem" => "undertow"),
    ("server" => "default-server"),
    ("http-listener" => "default")
]) - failure description: {"WFLYCTL0080: Failed services" => {"org.wildfly.undertow.listener.default" => "Address already in use: bind localhost/127.0.0.1:8080"}}
11:21:21,447 INFO  [org.jboss.as.server] (ServerService Thread Pool -- 43) WFLYSRV0010: Deployed "AaronsProtobuild.war" (runtime-name : "AaronsProtobuild.war")
11:21:21,463 INFO  [org.jboss.as.controller] (Controller Boot Thread) WFLYCTL0183: Service status report
WFLYCTL0186:   Services which failed to start:      service org.wildfly.undertow.listener.default: Address already in use: bind localhost/127.0.0.1:8080
WFLYCTL0448: 2 additional services are down due to their dependencies being missing or failed


11:21:20,330 ERROR [org.jboss.msc.service.fail] (MSC service thread 1-1) MSC000001: Failed to start service org.wildfly.undertow.listener.default: org.jboss.msc.service.StartException in service org.wildfly.undertow.listener.default: Address already in use: bind localhost/127.0.0.1:8080

The Key Line I’m choosing to focus on is: org.wildfly.undertow.listener.default: Address already in use: bind localhost/127.0.0.1:8080 this has been a recurring problem from the start of the build a quick fix guide:
https://stackoverflow.com/questions/35010515/error-when-jboss-starts-address-already-in-use
if you edit the Standalone.xml you can change the port number and fix the server problem that way.  But if you are going to edit the Standalone file then why not try this instead:
https://docs.jboss.org/author/display/WFLY10/Clustering+and+Domain+Setup+Walkthrough

That way I can set up a local area network with my computer and ease the workload on the rest of the group and make the fix as easily as requiring the server to install a Standalone file into the server.


The focus is on this section of the file
<interfaces>
        <interface name="management">
            <inet-address value="${jboss.bind.address.management:127.0.0.1}"/>
        </interface>
        <interface name="public">
            <inet-address value="${jboss.bind.address:127.0.0.1}"/>
        </interface>
    </interfaces>
    <socket-binding-group name="standard-sockets" default-interface="public" port-offset="${jboss.socket.binding.port-offset:0}">
        <socket-binding name="management-http" interface="management" port="${jboss.management.http.port:9990}"/>
        <socket-binding name="management-https" interface="management" port="${jboss.management.https.port:9993}"/>
        <socket-binding name="ajp" port="${jboss.ajp.port:8009}"/>
        <socket-binding name="http" port="${jboss.http.port:8080}"/>
        <socket-binding name="https" port="${jboss.https.port:8443}"/>
        <socket-binding name="txn-recovery-environment" port="4712"/>
        <socket-binding name="txn-status-manager" port="4713"/>
        <outbound-socket-binding name="mail-smtp">
            <remote-destination host="localhost" port="25"/>
        </outbound-socket-binding>
    </socket-binding-group>

Look at:
<inet-address value="${jboss.bind.address.management:127.0.0.1}"/>
and 
<socket-binding-group name="standard-sockets" default-interface="public" port-offset="${jboss.socket.binding.port-offset:0}">
and 
<socket-binding name="http" port="${jboss.http.port:8080}"/>
and 
<remote-destination host="localhost" port="25"/>
Looking to experiment with these variables with the hopes of creating a quick fix file that will fix the server overlap problem. 

