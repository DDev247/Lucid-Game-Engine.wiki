# How to use this

### First download the wrapper from [here](https://github.com/DDev247/Lucid-Game-Engine/tree/main/LucidWrapper/bin/Debug/net6.0-windows)
### Then, create a new project in VS using the WPF .NET Core 6.0 template, and add a nuget package called _Newtonsoft.Json_.
### After that, launch the wrapper and input your project's directory (where the .csproj file is located) and click download.
### Then go to your project and double-click the csproj file and add this:
    <ItemGroup>
        <Reference Include="Lucid Game Engine">
            <HintPath>Lucid\Lucid Game Engine.dll</HintPath>
        </Reference>
    </ItemGroup>

### After you add that, add this to your c# code:
    string[] fonts =
    {
        "Trebuchet MS"
    };

    MainInteraction.InitGE(this, mainGrid, fonts);
### Then, replace the <Grid> </Grid> in your xaml file with:
    <Grid x:Name="mainGrid">
        
    </Grid>
### Then run the project and it will throw an error but just close it.
### After it closes go to the bin/Debug/net6.0-windows folder and create this hierarchy of folders:
    assets>
        data>
        sound>
        sprites>
        settings.json (paste from [here](https://raw.githubusercontent.com/DDev247/Lucid-Game-Engine/main/settings.json) to your file)
### Then you should be good to go.