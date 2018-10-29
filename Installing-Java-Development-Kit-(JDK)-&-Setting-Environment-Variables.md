## Installing JDK (Windows)

Visit the [Java Download Page](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and scroll down to download the appropriate version for your Operating System.  

![](https://i.inventivetalent.org/2018/10/29/c03e3f0800_VirtualBox.png)  


If you decide to change the installation location, make sure to remember where you installed it. You will need that path to set the Environment Variables.  
![](https://i.inventivetalent.org/2018/10/29/fa941fa9db_VirtualBox.png)  

If you don't already have Java installed, the JDK installer will also install that for you.


## Setting Environment Variables (Windows)  
In order for PluginBlueprint to be able to create your plugin's .jar file, you first need to tell your computer where to find the neccessary software you installed in the previous step.  

* In the Windows Explorer, right-click on **This PC** and click **Properties** in the menu.  
![](https://yeleha.co/2PrA1mN)
* Click **Advanced system settings** in the left panel  
![](https://yeleha.co/2PuMwOz)
* Make sure you're in the *Advanced* tab and click **Environment Variables**  
![](https://yeleha.co/2PpPNyO) 
* Select the *Path* entry in *System variables* and click **Edit**  
![](https://yeleha.co/2Poi3ll)
* Create a new entry by clicking on **New** and insert the path to the JDK you previously installed and append `\bin` to the end  
![](https://yeleha.co/2Pv7IEe)
* That's it! Now you can close all of the openened windows by clicking **Ok** and you should be good to go :)
* (If you had the PluginBlueprint Editor open while installing, you probably have to close & reopen it for the changes to apply)