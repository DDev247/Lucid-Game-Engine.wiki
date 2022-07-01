# How to use this

## New: Using the _Lucid Hub_
1. Download the Lucid Hub from the releases: all hub releases are marked with the tag _hub-(version)_
2. Unpack the downloaded zip  
3. Run the _LucidHubUpdater.exe_  
4. Let it update and then create a new project.  
5. Set your code editor's .exe file (ex. [...]\IDE\devenv.exe) in settings and click save  
6. Click on your project, and you are done, but! for the first compilation, you need to copy the contents of the folder _COPY_ from the bin folder to your project's compiled folder.

## Manually (OUTDATED DO NOT USE):

1. Download the wrapper from [here](https://github.com/DDev247/Lucid-Game-Engine/tree/main/LucidWrapper/bin/Debug/net6.0-windows)  
2. Create a new project in VS using the WPF .NET Core 6.0 template, and add a nuget package called _Newtonsoft.Json_.  
3. launch the wrapper and input your project's directory (where the .csproj file is located) and click download.  
4. Go to your project and double-click the csproj file and add this:  
```
<ItemGroup>
    <Reference Include="Lucid Game Engine">
        <HintPath>Lucid\Lucid Game Engine.dll</HintPath>
    </Reference>
</ItemGroup>
```
5. Add this to your c# code:  
``` 
string[] fonts =
{
    "Trebuchet MS"
};

MainInteraction.InitGE(this, mainGrid, fonts);  
```
6. Replace the Grid in your XAML file with:  
```    
<Grid x:Name="mainGrid">
        
</Grid>
```
7. Run the project and it will throw an error but just close it.  
8. After it closes go to the bin/Debug/net6.0-windows folder and create this hierarchy of folders:  
```   
assets>  
      data>  
      sound>  
      sprites>  
      settings.json (paste from https://raw.githubusercontent.com/DDev247/Lucid-Game-Engine/main/settings.json to your file) 
``` 
Then you should be good to go.  