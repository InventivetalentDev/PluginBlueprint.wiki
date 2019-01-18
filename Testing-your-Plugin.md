PluginBlueprint makes it really easy to test & debug your plugin.  
After compiling your plugin (`Compile -> Generate Code, Compile, Package`) you can simply test your plugin using the `Run` Menu and `Start Server`. This will launch a standard spigot server using the `.jar` you provided when creating your project and with your plugin installed. The server will run on Minecraft's default port (25565).  
![](https://yeleha.co/2U3jNPH)  

When performing actions you're handling in your blueprint, you will see the "route" it takes through the nodes:  
[![](https://thumbs.gfycat.com/InformalWhisperedFishingcat-size_restricted.gif)](https://gfycat.com/InformalWhisperedFishingcat)  

When you make changes to your blueprint, you can recompile it (`Compile -> Generate Code, Compile, Package`) and quickly reload the plugin on the server using `Run -> Reload Plugin`