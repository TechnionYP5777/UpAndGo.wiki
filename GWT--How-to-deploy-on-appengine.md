1. In case you haven't done this already, create a [new project](https://console.cloud.google.com/projectcreate) at Google Cloud Platform
2. Write down your Google project ID. You can find it on your project dashboard.
3. Edit the following property on the pom.xml file with your project ID:
```
<properties>
    <appengine.appId>YourProjectID</appengine.appId>
</properties>
```
for example
```
<properties>
    <appengine.appId>upandgo-168508</appengine.appId>
</properties>
```
4. You need to have your [gcloud sdk](https://cloud.google.com/sdk/) installed and initialized with your project (re-initialize using `gcloud init`)
5. Open a terminal on the main project folder (where the pom.xml file is located) and run those commands:
```
mvn clean
mvn appengine:deploy
```