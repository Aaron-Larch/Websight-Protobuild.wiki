Step 1. Go to the Help tab in the top most ribbon: Help -> Eclipse Marketplace
Step 2. Search for JavaEE. if the software is not there then use the search bar to find it.  Search bar is located in the upper left corner of the window
Step 3: Install Eclipse Java EE Developer Tools
Be sure to install the following libraries when given the option:
Eclipse CVS
Eclipse XSL Developer
JAX-WS DOM
JAX-ws Tools
Click confirm and accept the license agreement. don’t worry if you missed a library you can always go back again and install what you missed or to add new things at a later date
Step 4: Ignore any third party warnings and click the “install anyway” button and continue on.
Step 5: restart Eclipse
Step 6: go to File->new->new project->web-> Dynamic web Project
Step 7: Give the project a name to save yourself time and later steps RestApiJerseyTest But this is optional and if you have a better name by all means use it.
Step 8: Click the button Java Runtime it will take you to a new window and will give you a list of servers.  Go to the server called “Red Hat JBoss Middleware” open the file and install the server.
Step 9: when prompted by the application load the server in a location you can rembuer for later
Step 10: Ignore any third party warnings and click the “install anyway” button and continue on. The code will ask for a reboot click yes.
Step 11: Go to File->new->new project->web-> Dynamic web Project again Follow step 7 again.
Step 12: Click the New Runtime server button
Step 13: DO NOT CLICK THE CREATE NEW SERVER CHECKBOX!! It will create a new server on the default port of “localhost:8080” locking you out of that Port.
Step 14: You will be given a list of servers Click on the Jboss Community server.  You will the be presented with a long list of options. Scroll down to the “WildFly” section and choose version 16. The project can work with other versions but will require large scale conversion to get to a running state
Step 15: Give the Runtime server a name if you want it wont impact the final state of this build.  Then Click the text link “Download and install runtime” above the brows button on next to the home directory field. Wait for files to install. 
***NOTE: IF YOUR USING A THUMB DRIVE TO STORE THE SERVER THIS STEP WILL TAKE 2 HOURS OR MORE AND IS PRONE TO FILE CORRUPTION!!! USE CAUTION WHEN TAKING THIS STEP***
Step 16: Click the finish button. Check the Dynamic Web Module version field make sure its 4 or higher though if your not using JRE 11 or higher you might need to use an earlier version. Try looking around the 2-3 range for a start.
Step 17: Click the next button twice. The fist click is for the project import option you can use it to move in your project java files if you want. I prefer the manual method my self.  The second page is the Web.xml auto generating page. If you were making a new project you would want to click that check box before clicking finish. But we will be replacing that file later so there is no point to this right now.
Step 17.5 if you are making a new progect and have forgotten to do the previous step go here
https://crunchify.com/how-to-build-restful-service-with-java-using-jax-rs-and-jersey/
and follow step 2 to add a Web.xml file post project creation.
------Web Project Environment complete------ 
Step 18: Import the “Websight Protobuild” from GitHub.
Step 19: open the RestApiJerseyTest Java project and go to Java Resource->src->JavaCallFile copy the package and paste it in your web project in the Java Resource->src folder. This will cause the project to be riddled with Errors. Don’t worry that is supposed to happen we will fix those errors shortly.
Step 20: Go to the RestApiJerseyTest Java project and go to Java Class folder. You are looking for the files that do not have the Java package icon in the folder graphic. Go to the Web Content Folder and open it check to see if these files are present:
ChartBuild.jsp
DisplayPage.jsp
Modal.jsp
SearchFile.jsp
web.xml
wileLoopTest.jsp
then check the lib folder make sure these files are present:
aopalliance-repackaged-2.5.0.jar
hk2-api-2.5.0.jar
hk2-locator-2.5.0.jar
hk2-utils-2.5.0.jar
jakarta.activation-api-1.2.1.jar
jakarta.annotation-api-1.3.4.jar
jakarta.inject-2.5.0.jar
jakarta.json-1.1.5.jar
jakarta.json-api-1.1.5.jar
jakarta.json.bind-api-1.0.1.jar
jakarta.persistence-api-2.2.2.jar
jakarta.servlet-api-4.0.2.jar
jakarta.ws.rs-api-2.1.5-sources.jar
jakarta.ws.rs-api-2.1.5.jar
jakarta.xml.bind-api-2.3.2.jar
javassist-3.22.0-GA.jar
jersey-client.jar
jersey-common.jar
jersey-container-servlet-core.jar
jersey-container-servlet.jar
jersey-hk2.jar
jersey-media-jaxb.jar
jersey-media-json-binding.jar
jersey-media-sse.jar
jersey-server.jar
org.osgi.core-4.2.0.jar
osgi-resource-locator-1.0.1.jar
validation-api-2.0.1.Final.jar
yasson-1.0.3.jar
If everything is present copy the entire web contents folder and then click on the web contents folder in you Dynamic Web Project and click paste to over write the existing web contents folder.  You will be given a prompt to confirm this operation select the replace option to confirm.
-----Web Project Populated----
Step 21: Create a new Java project folder.  You do not need to necessarily do these next steps but it will make for a cleaner workbench in the end.
Step 22: Create 2 packages “javaDemo” and “Junit” name and case don’t really matter in the grand scheme of things but you must keep a consistent naming convention throughout the project or else you import statements will not work.
Step 23: go to SQLLinkFile->src and find the package name that match the package names created in step 22 copy and paste to contents from the import file to the java project you just created.
Step 24: the Junit Package should now be crawling with error. Don’t worry that’s supposed to happen it just means that you need to install the Junit 5 library so your project knows what a Junit is.  To do this open any of the Junit files and expand the imports tab  hover you mouse over any of the  org.junit.jupiter imports. NOTE this process will work with any of the org.junit imports but only the Jupiter extension works in Junit5 the rest default to Junit4 and you’ll have to repeat the process a second time to get complete library coverage.
Step 25: hovering the mouse over org.junit.jupiter will cause the qick fix option tab to appear. Scroll down to the bottom option that says “fix Project set up” this will automatically give you the option to import Junit5 into your project.  If this option dose not show up it will give you the option to fix the problem manually. Taking that option opens the project build path, go to the libraries tab, Click the Add libraries button, Select the junit option, select Junit5 from the drop down menu and click apply.  Click the Apply and close button at the bottom and now all the errors in your java project are fixed.
-----Java Project Build Complete-----
Step 26: For the final part of this install process you need to add the new java project as a remote library to your web project.  Go to Java resource and open the build record file.  Hover the mouse over import javaDemo.Reports;  on line 17 to bring up the quick fix option menu. Select the “fix Project set up” option to bring up the build path menu.
Step 27: In the projects tab click on the class path option and then click the add button this will bring up a window of all the existing projects on your workplace. Select the Java project you just created and click OK.
Step 28: open the java project and click on the native library location. Click the edit button this will bring up the library location widow. Click on the workplace option and a new window will pop up with all your projects. Select the same java project as before. And then click Ok to close the window and Click OK again to assign the library.
Step 29: go to the libraries tab and click the modulpath, then click the add libraries button and follow step 25 to add the Junit5 to the web project.
Step 30:  then go to Deployment Assembly click the add button and then click the project option and click the add button. Then click the apply and close button.
Step 30.5: If you have errors accruing after this you may have a Version issue to fix this you must make all three fields match the Project Facets, JRE, and Compiler version. It does not matter what version you run just that all versions are the same.
-----Connected projects together -----
Step 31: Check your Web.xml file <display-name>RestApiJerseyTest</display-name> Check to see if the name matches the project name.  go into server tabs and right click the runtime to launch in debug mode.
Step 31.5 if the default server 8080 is already in use go to Filesets->Configuration File->standalone.xml
Go to line 510 and change port 8080 to 8181 your web url should now read
Localhost8181/project name/ 


