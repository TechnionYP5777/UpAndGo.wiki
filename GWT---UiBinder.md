## UiBinder  
  
There are some techniques to make writing UI easier in GWT. One of them is UiBinder that allows to generate DOM or Widget structures from ui.xml template files. It allows you to decouple your UI code from client java code, so that you can change your UI easily without recompiling the whole project. Let’s see how it works.  
  
1) Right-click on a “client” package and choose **New→GWT→UiBinder**.  
  
2) Uncheck “Generate sample content”.  
  
3) Name the binder. I’ll use name “LittleForm”.  
After creation you’ll see something like this:  
![](https://github.com/TechnionYP5777/UpAndGo/blob/master/images/uiBinderJavaCode.png?raw=true)  
  
4) In the “LittleForm.ui.xml” we can create complex object structures as we see fit. There is an example (Note, that you can use your java widget classes inside the html structure. In the following example it’s Label):  
![](https://github.com/TechnionYP5777/UpAndGo/blob/master/images/uiBinderHtmlCode.png?raw=true)  
And as a result we will see this in browser:  
![](https://github.com/TechnionYP5777/UpAndGo/blob/master/images/uiBinderOut.png?raw=true)