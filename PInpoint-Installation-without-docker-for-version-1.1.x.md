# System Requirements ( Still we need to validate these options !)
## Option 1: Two Ubuntu instaleld VM's or machines will be required for the following components (In-Premise):
- First One for Agent and TestAPP and Second one will host HBASE, Collector & Web-APM-UI.
## Option 2: 1 Windows and One Ubuntu instaleld VM's or machines will be required for the following components (In-Premise):
- Windows Box will host  Agent and TestAPP and Ubantu will host HBASE, Collector & Web-APM-UI.
## ## Option 3: 1 Windows and One Cloud Hosted Ubuntu instaleld VM's or machines will be required for the following components (Cloud based /As-A-Service Model):
- Windows Box will host  Agent and TestAPP and Cloud based Ubantu will host HBASE, Collector & Web-APM-UI.


## Prerequisite software installation steps in both boxes 
1. JDK 6 [Ubuntu-JDK6](http://askubuntu.com/questions/67909/how-do-i-install-oracle-jdk-6)
2. JDK 7 [Ubuntu - JDK7](http://stackoverflow.com/questions/16263556/installing-java-7-on-ubuntu)
3. Add below varaibles in /etc/proflie 
   JAVA_6_HOME=/usr/lib/jvm/java-6-oracle
   JAVA_7_HOME=/usr/lib/jvm/java-7-oracle
   Source the file "source /etc/profile" this will make the Env variables added effective in the current terminal.

4. Tomcat 6 or 7 [Ubuntu - Tomcat](https://www.digitalocean.com/community/tutorials/how-to-install-apache-tomcat-7-on-ubuntu-14-04-via-apt-get)

## Hbase Collector Web installation steps

1. Download Hbase 1.0.x [Hbase-1.0.2](http://www.eu.apache.org/dist/hbase/hbase-1.0.2/hbase-1.0.2-bin.tar.gz) to /opt.
2. tar -zxf "hbase-1.*-bin.tar.gz".
3. Add HBASE_HOME to /etc/profile
    HBASE_HOME=/opt/hbase-1.0.2
   Source file by running command "source /etc/profile"
4. Copy the contents from link [hbase-create.hbase](https://github.com/PerfGeeks/pinpoint/blob/master/scripts/hbase-create.hbase) and save it locally as "hbase-create.hbase"
5. Start the habse, "$HBASE_HOME/bin/start-hbase.sh"
6. $HBASE_HOME/bin/hbase shell /path to/hbase-create.hbase
7. Download Collector and Web war from [Downloads](https://github.com/naver/pinpoint/releases/tag/1.1.1) 
8. Start tomcat and deploy the war file and launch the url.

## Test App and Agent installation
1. Generate a TestApp war file from source code present in path [TestApp](https://github.com/PerfGeeks/pinpoint/tree/master/quickstart/testapp)
2. Start tomcat and deploy the war file and check if the test app is working fine.
3. Download Agent jar from [Agent](https://github.com/naver/pinpoint/releases/tag/1.1.1) to /opt
4. set env variable $AGENT_PATH to "/opt/pinpoint-agent" in file "/etc/profile" and Source it using command "source /etc/profile"
5. Stop Tomcat, in catalina.sh add below 
   CATALINA_OPTS="$CATALINA_OPTS -javaagent:$AGENT_PATH/pinpoint-bootstrap-$VERSION.jar"
   CATALINA_OPTS="$CATALINA_OPTS -Dpinpoint.agentId=100"
   CATALINA_OPTS="$CATALINA_OPTS -Dpinpoint.applicationName=Test"
6. Add Collector IP in Agent config file present in path "$AGENT_PATH/pinpoint.config"
7. Start tomcat

That's all there is to it.



