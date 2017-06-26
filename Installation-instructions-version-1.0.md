This page is a how-to guide for making a Sterile Import into Eclipse and running the program.<br>
# Plugins requirements
1. For App Engine, install [Cloud Tools for Eclipse](https://cloud.google.com/eclipse/docs/quickstart).
2. For GWT, install the [GWT Eclipse plugin.](http://gwt-plugins.github.io/documentation/)<br>

or download them through Eclipse Marketplace.
# Download Up&Go
Clone the project’s repository to your computer:
```
git clone https://github.com/TechnionYP5777/UpAndGo.git
```
##  Import from Eclipse as Maven Project 
 1. In Eclipse, go to “File->Import->Existing Maven Project” and choose the `UpAndGo` directory.
Ensure that the line under 'Projects' now specifies `UpAndGo:UpAndGo:0.0.1-SNAPSHOT',check the box and click 'finish'.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/maven_import_new.png)<br>
2. Let Eclipse download and import all the required dependencies (including Eclipse Tycho). This may
take a few minutes if done for the first time (Maven caches packages in the `~/.m2/repository`).
Restart Eclipse if necessary.<br>

## Did you forget anything?
 If done properly until now, there should be an open project in Eclipse called
`UpAndGo`.<br> 
No erros  should appear, especially not import
errors.
dependencies were successfully installed.

## Run configuration
Create the run configuration:

1. Go to “Run→Run configurations...”

2. Select “Eclipse Application” and click on the little “New” icon button above it to create a new
configuration, which will be called “New_configuration” or something similar. Click on the newly
created configuration.<br>
* In the “Main” tab:<br>
Under the “Project” box, make sure that “UpAndGo” is selected.<br>
Under the “Main class” box, make sure that “launcher.Launcher” is selected.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/runConfig.png)
* Rename the configuration (for your own convenience),
* then hit “Apply” and “Close”
 Run the project using the newly created run configuration!