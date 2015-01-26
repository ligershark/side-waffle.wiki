## Name cannot begin with the '$' character
>
```
Build FAILED.
       "C:\path\VsixConsoleAppTemplate.csproj" (default target) (1) ->
       (ls-PreprocessProjectFiles target) -> 
         C:\path\..\ligershark.templates.targets(815,5): error : Name cannot begin with the '$' character, hexadecimal value 0x24. Line 10, position 6. [C:\path\VsixConsoleAppTemplate.csproj]
```

This can happen when you have a replacement that modifies the .csproj such that it is no longer valid XML. For example ([source](https://github.com/LogikBlitz/ConsoleTemplateTest/issues/1))

```
    <add key="RootNamespace" value="$companynamespace$.$safeprojectname$"/>
    <add key="AssemblyName" value="$companynamespace$.$safeprojectname$"/>
```

When the replacements are processed the .csproj file ends up having the following.
```
<$companynamespace$.$safeprojectname$>$safeprojectname$</$companynamespace$.$safeprojectname$>
```

### Resolution
If you do not need to do replacements on the project file, then add *.csproj (_or whatever the extension is for your case_) to the ```Exclude``` list in ```_preprocess.xml```.

You can also make your replacement strings more unique so that there are no conflictions and only the exact lines you intend are replaced.