
# Tutorial: Setting up Atmosphere to use Tomcat in Netbeans


## Limitations to using Tomcat

Tomcat version 6 does not include Websocket support so you will only get Polling, Long-Polling and Comet support to work. If you need Websocket support, please try Glassfish or Jetty instead.


## Download Software
You will need to download a number of things to begin, some of this stuff I'm sure you have already but just to be thorough.

* [[Netbeans 6.9.1|http://netbeans.org/community/releases/69/]] (Netbeans 7 has not been tested yet)
* [[Tomcat 6.x|http://tomcat.apache.org/download-60.cgi]] (Tomcat 7 has not been tested yet)
 * Make sure to download an archive distribution of tomcat. Do not use the windows installer!
* [[RPGGameDemo|https://sites.google.com/site/atmosphereframeworkwiki/getting-started/tomcat-in-netbeans/RPGGameDemo.zip?attredirects=0]]
 * This is a complete Netbeans project that includes all necessary atmosphere libraries, a fully custom client and server implementation.

## Install Software

Install Netbeans if you don't have it already installed.
Extract tomcat into a folder of your choosing. (make sure you do NOT to use the windows installer, if you're on windows, use the zip file download instead. Netbeans cannot start/stop tomcat if it was installed by the installer as the installation is missing some key start/stop scripts)
Extract the RPGGameDemo.zip file to a directory of your choosing. Usually it would be the NetBeansProjects folder located under your My Documents directory (if you're on windows).

## Configure Tomcat

The only complicated step will be configuring tomcat to use NIO, a non-blocking connector. To do this, navigate to Tomcat's conf directory and open the server.xml file. 

Find the lines in the file that looks like this...

```
    <Connector port="8080" protocol="HTTP/1.1" 
               connectionTimeout="20000" 
               redirectPort="8443" />
```
    
You will want to perhaps comment that line out (you may need it later depending on whether or not you'll need a blocking connector for other uses). Then paste the following line so your file should read like this....

```
    <!--<Connector port="8080" protocol="HTTP/1.1" 
               connectionTimeout="20000" 
               redirectPort="8443" />
    -->
	<Connector connectionTimeout="20000" port="8081" protocol="org.apache.coyote.http11.Http11NioProtocol" redirectPort="8443"/>
```

This new connector line will enable the NIO non-blocking protocol on port 8081. If you want to use a blocking protocol for other areas of your application, feel free to uncomment the other connector once you're done with this tutorial and experiment with it.

## Point Netbeans to your new Tomcat server

1. Start Netbeans 
2. In the menu at the top click on Tools -> Servers. 
3. Click Add Server...
4. Select Tomcat 6.0 in from the list of servers
5. Click Next
6. Set the Server Location to the directory you extracted Tomcat into.
7. Enter a Username and Password. If this is a fresh install of tomcat, this operation should create a new manager for you with these credentials. 
8. Click Finish

## Run the demo!

It should be straight forward to run the demo at this point. Simply use File -> Open Project and open the RPGGameDemo project and click the Run or Debug buttons at the top. 

**TIP:** If Netbeans is telling you there is a Missing Server, it is likely because you called the Tomcat server you setup a different name than I have in my project. The name the project is expecting is Tomcat 6.0, the default name given if there are no other tomcat servers present. To fix it, simply right click on the project and at the bottom you should see Resolve Missing Server Issue.... Click this and select the Tomcat server you created for the tutorial. Done.
