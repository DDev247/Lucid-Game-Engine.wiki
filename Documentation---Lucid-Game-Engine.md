# Documentation
This is the documentation for the Lucid Game Engine. Currently under construction.  
> *I really need to make a template or script to do this for me*

## LucidGE.Interaction
Contains all of the important classes.

***
***

### LucidGE.Interaction.MainInteraction (class)
Main class for the Engine.

***

#### MainInteraction.InitGE();
The main 'Entry point' of the engine

##### Usage
```
string[] fonts = {
    "Trebuchet MS"
};
MainInteraction.InitGE(this, grid, fonts);
```

##### Overloads:
MainInteraction.InitGE(Window curWindow, Grid curGrid);  
MainInteraction.InitGE(Window curWindow, Grid curGrid, string[] neededFonts);

##### Variables
**curWindow** : the window the engine will use.  
**curGrid** : the grid to attach all the things to (UI grid, and others).  
**neededFonts** : the needed fonts. So if your text uses a font that may not be on the users system.  

***

#### MainInteraction.CaughtException();
Function for exception catching which supports ***maybe unsafe*** continuing of execution (the next code blocks will be executed)  
Do mind that it logs an error into the **InternalDebugger** and **Debug** classes.

##### Usage
```
try
{
    // Do stuff
}
catch (Exception ex)
{
    MainInteraction.CaughtException(ex);
}
```

##### Overloads:
MainInteraction.CaughtException(Exception ex);

##### Variables
**ex** : the exception caught in the try{} catch(Exception ex){} thing

***

#### MainInteraction.FontExists();

##### Usage
Use to check if a fonts exists.  
Used in the **MainInteraction.InitGE()** function when checking for needed fonts.

##### Overloads:
MainInteraction.FontExists(string fontName);

##### Variables
**fontName** : the font to check

##### Returns:
Boolean representing if the font exists.  
True or False.

***

#### MainInteraction.SaveLogs();
Saves the logs to disk.

##### Usage
Use when you want to save the logs. For example:
```
MainInteraction.SaveLogs();
// Some unsafe code that may crash the thread or something idk
Debug.Log("Examples", "We didn't crash!");
```

##### Overloads:
MainInteraction.SaveLogs();

##### Variables:
No overload contains any variables.

***

#### MainInteraction.IsApplicationActive();
This function is undocumented. Don't use this in your code (idk why it is public then)

***
***