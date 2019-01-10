# onLoad, onEnable, onDisable
and `onCommand` & `onTabComplete` are special methods of the JavaPlugin class.  
To utilize them, simply add a *JavaPlugin* node, enable the respective outputs and add the method nodes. They do not require a EXEC input connection and will be executed automatically.  
![](https://yeleha.co/2QrAFNE)  
https://bukkit.gamepedia.com/Plugin_Tutorial#onEnable()_and_onDisable()


# Handling Commands
Logs the first argument of a command to the console. Requires the command to be configured in `Project > Edit Project Information`
![](https://i.imgur.com/uPgQKwb.jpg) 
([Bigger Image](https://i.imgur.com/uPgQKwb.jpg))  
https://bukkit.gamepedia.com/Plugin_Tutorial#Commands


# Handling Events
Sends `*break*` to the player when they break a block
![](https://i.imgur.com/gyYJ0lk.png)  

# Schedulers
![](https://yeleha.co/2AzNIHH)
([bigger image](https://yeleha.co/2AzNIHH))


# Generic Examples

## Spawn a HEART particle at 100,100,100
![](https://yeleha.co/2Azqr8Z)
([bigger image](https://yeleha.co/2Azqr8Z))  


## Send Message with Player's name on join
![](https://yeleha.co/2ABO4gW)