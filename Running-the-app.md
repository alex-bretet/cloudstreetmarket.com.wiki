#### Install Tomcat 8
You must have a %CATALINA_HOME% environment variable pointing to the root directory of a Tomcat8.

#### Deploy the WARs in Tomcat
After a mvn `clean install build`, copy the wars:
```
/workspace/cloudstreetmarket.com/cloudstreetmarket-parent/cloudstreetmarket-api/api.war
/workspace/cloudstreetmarket.com/cloudstreetmarket-parent/cloudstreetmarket-webapp/target/portal.war
/workspace/cloudstreetmarket.com/cloudstreetmarket-parent/cloudstreetmarket-websocket/target/ws.war
```
Paste them in the `/webapps` directory of your tomcat.

#### How to emulate locally an OAuth2 authentication with Yahoo!
Add the following host alias entry to your local machine 
(In the file /etc/hosts or \WINDOWS\system32\drivers\etc\hosts if you are on windows)

```
  127.0.0.1			cloudstreetmarket.com
```

#### Install Apache HTTP Server 
#### How to proxy Tomcat with Apache HTTP
Use the versionned [httpd.conf](https://github.com/alex-bretet/cloudstreetmarket.com/blob/master/app/apache/httpd.conf)

> _**At this point, you should be able to access the application from http://cloudstreetmarket.com**_

#### How to enable WebSocket features
Edit Tomcat /conf/context.xml file and add the following Valve configuration:
```
  <Valve className="edu.zipcloud.catalina.session.RedisSessionHandlerValve" asyncSupported="true"/>
	<Manager className="edu.zipcloud.catalina.session.RedisSessionManager"
			 host="localhost" 
			 port="6379" 
			 database="0" 
			 maxInactiveInterval="60"/>
```
#### Install the 3 following jars in Tomcat /lib directory
* [commons-pool2-2.2.jar](https://github.com/alex-bretet/cloudstreetmarket.com/blob/master/app/tomcat/lib/commons-pool2-2.2.jar)
* [jedis-2.5.2.jar](https://github.com/alex-bretet/cloudstreetmarket.com/blob/master/app/tomcat/lib/jedis-2.5.2.jar)
* [tomcat-redis-session-manager-2.0-tomcat-8.jar](https://github.com/alex-bretet/cloudstreetmarket.com/blob/master/app/tomcat/lib/tomcat-redis-session-manager-2.0-tomcat-8.jar) Generated from [the fork](https://github.com/alex-bretet/tomcat-redis-session-manager ) / Not tested in production yet

#### Install and run MySQL Server 
_Because HSQLDB was only embedded until [v7.0.0.RELEASE](https://github.com/alex-bretet/cloudstreetmarket.com/releases/tag/v7.0.0.RELEASE)_

In MySQL Server:

1. Create a "csm" database
2. Create a technical user identified by the credentials defined in the config file [csmcore-config.xml](https://github.com/alex-bretet/cloudstreetmarket.com/blob/master/cloudstreetmarket-parent/cloudstreetmarket-core/src/main/resources/META-INF/spring/csmcore-config.xml) and the properties file [cloudstreetmarket.properties](https://github.com/alex-bretet/cloudstreetmarket.com/blob/master/app/cloudstreetmarket.properties)

Basically:
`CREATE USER 'csm_tech'@'localhost' IDENTIFIED BY 'csmDB1$55';`

`GRANT ALL PRIVILEGES ON * . * TO 'csm_tech'@'localhost';`

#### Migrate the DB to the latest version of the schema
1. Install Maven 3 on your computer
2. Run the following command:
`mvn clean install -Pcsm_dev`

You should see the following steps in the Maven build stacktrace:
```
[INFO] Creating schema "csm" ...
[INFO] Creating Metadata table: "csm"."schema_version"
[INFO] Current version of schema "csm": 0
[INFO] Migrating schema "csm" to version 1.0
[INFO] Successfully applied 1 migration to schema "csm" (execution time 00:00.883s).
```
#### Install RabbitMQ Server.
1. If you are on Windows OS, it is a prerequisite to download and install Erlang (http://erlang.org/download.html)
2. Then (for all OS), follow the instruction on https://www.rabbitmq.com/download.html

3. Create a JMS_USER_ACTIVITY queue
4. Enable rabbitmq_stomp plugin with the command line:
```
$ rabbitmq-plugins enable rabbitmq_stomp
```
This will change the RabbitMQ port from /127.0.0.1:52144 => /127.0.0.1:61613

#### Install the Redis Server
Please refer to the chapter 8 of Spring MVC Cookbook for instruction

Otherwise, for Linux / MacOS:
```
wget http://download.redis.io/redis-stable.tar.gz
tar xvzf redis-stable.tar.gz
cd redis-stable
make
```

or for Windows:
Follow the instruction on https://github.com/ServiceStack/redis-windows until the point 4 (Run redis-cli.exe to connect to your redis instance)

#### Run Redis server
On Linux / Mac OS, execute the following command:
`$ src/redis-server`

On Windows, execute the following command:
```
cd c:\redis
redis-cli.exe
```

#### Run the app
Call for the URL http://cloudstreetmarket.com in your favourite browser (Chrome preferred).

#### Enjoy! :trumpet: :hear_no_evil: :sparkles: