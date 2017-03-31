## 1. Set up.  
  
First of all we need to install Google plugin for Eclipse. Note, that it needs Java 1.7:  
1) In Eclipse Menu navigate to **Help→Install new software**.
2) Press **Add...** in **Work with** textbox and add "https://dl.google.com/eclipse/plugin/4.6" as Location. (4.6 - for Neon, 4.5 - for Mars, 4.4 - for Luna)
3) Install "Google Plugin for Eclipse" and "SDKs" (you can uncheck “Google App Engine Tools for Android” (inside “Google Plugin for Eclipse”) if you want).
  
  
  
## 2. Create a Web Application. 
  
1) In Eclipse select **File→New→Other...→Google→Web application project**.
  
2) Uncheck “Use Google App Engine”.
  
3) Uncheck “Generate project sample code”.  
![](https://github.com/TechnionYP5777/UpAndGo/blob/master/images/newWebAppProj.png?raw=true)  
  
4) Go to **src→gwt_hello**, make a right click on it and choose **New→GWT→Module**.  
  
5) In the main package you will see xml file with the name of your module, which is basically your module’s manifest. In addition, you can see that new package named “client” was also created.  
![](https://github.com/TechnionYP5777/UpAndGo/blob/master/images/basicProjStructure.png?raw=true)  
**_client_**: code that will eventually be compiled to JavaScript and run as client code in the browser. You can specify additional packages that you want to translate to JS by adding additional entries “source” and specify their attribute “path” in your module’s manifest (hello.gwt.xml in example above).  
  
6) Now we will want to create entry point to the application. Open hello.gwt.xml and add attribute “rename-to” to “module”. Give it value “Hello” or any other (it will be a shortcut name for your application). Now go to the **src→gwt_hello.client**, make a right click on it and choose **New→GWT→Entry Point Class**. Name it “Home” or any other (note that besides creating new file named “Home.java”, a new entry “entry-point” was added to the “hello.gwt.xml”).  
  
7) Now we will create a host html file. Go to the **war**, make a right click on it and choose **New→GWT→HTML Page**. Name it “index.html”. You can uncheck “Support for browser history” for now.
Final project structure:  
![](https://github.com/TechnionYP5777/UpAndGo/blob/master/images/finalHelloGwtProjStructure.png?raw=true)
  
8) Note, that if you want to change module’s name in “rename-to” afterwards, make sure that in your “index.html” file entry “script” has attribute src=“_<module_name>/<module_name>_.nocache.js”.  

  
  
## 3. Run locally in super development mode.  
  
1) Open “Home.java”.  
2) In Eclipse menu navigate to **Run As...→Web Application (GWT Super Dev Mode)**. This creates a Web Application launch configuration for you and launches it. The web application launch configuration will start a local web server and GWT super development mode server.  
Note, that by default some static port is used for server and client. If you want to change it, go to **Run→Run Configurations…→Web Application→index.html**, and in tabs “Server” and “GWT” check in “Automatically select unused port”.  
3) You will see “Development Mode” tab (next to Error log, Console, etc…) with URL. Double-click on it and it will open your application in your default browser.  
4) At this point, after any changes in source files you can simply click “Refresh” back in your browser to see your changes.  
  
  
  
## 4. Styles and themes.  
  
To set application theme as one of the existing themes, add to the xml manifest new entry `<inherits name=”com.google.user.theme.THEME_NAME”/>`. There are three basic themes: “_standard.Standard_”, “_chrome.Chrome_” and “_dark.Dark_”. 
  
  
## 5. Some useful classes and methods.

1) **EntryPoint** – interface to allow a class to act as a module entry point.  
2) **RootPanel** – the panel to which all other widgets must ultimately be added. RootPanels are never created directly. Rather, they are accessed via RootPanel.get().  
You can also use get() to access any block or widget inside your html body. E.g. if we define <div id=”myDiv”/> inside it, then we can access it by calling RootPanel.get(“myDiv”);  
3) **panel.add(Widget w)** – add new widget to panel (here: panel = RootPanel.get(...)).  
4) **new Label(String text)** – creates a (widget) label with specified text.  
5) **new Button(String text)** – creates a (widget) button with specified text.  
6) Here is a Widget gallery for all types of  widgets that are supported by GWT: [WidgetGallery](http://www.gwtproject.org/doc/latest/RefWidgetGallery.html).  
7) **Window.alert(String msg)** – creates alert window in front of user.
 
  

