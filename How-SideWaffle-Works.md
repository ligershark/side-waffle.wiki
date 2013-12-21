SideWaffle consists of the following components.

 1. VSIX Project
 1. Template/Snippet content
 1. [TemplateBuilder](https://github.com/ligershark/template-builder) NuGet package

The [TemplateBuilder](https://github.com/ligershark/template-builder) NuGet package contains all of the logic, which is invoked during build, to populate the created .vsix file. Since that's the case this article is going to be more of a ***How does TemplateBuilder work***.

TemplateBuilder has a main MSBuild targets file,```ligershark.templates.targets``` ([source](https://github.com/ligershark/template-builder/blob/master/tools/ligershark.templates.targets)). When the TemplateBuilder NuGet package is installed into a project the build process for that project is extended. In SideWaffle the [TemplatePack](https://github.com/ligershark/side-waffle/tree/master/TemplatePack) project is a VSIX project that has this NuGet package installed. When this NuGet package is installed into a VSIX or VS Package project (_any project that outputs a .vsix file_) an import to ```ligershark.templates.targets``` is inserted into the project file. An assets tag that looks like the following will be inserted into the .vsixmanifest file

The build process will be modified in the following ways.

 1. Before compile remove files under _ItemTemplates_,_ProjectTemplates_, and _Snippets_ from the list of files to be built.
 1. Convert contents under _ItemTemplates_ into item templates in the generated .vsix
 1. Convert contents under _ProjectTemplates_ into project templates in the generated .vsix
 1. Convert contents under _Snippets_ into snippets in the generated .vsix.

```
   <Assets>
    <Asset Type="Microsoft.VisualStudio.ItemTemplate" Path="Output\ItemTemplates" />
    <Asset Type="Microsoft.VisualStudio.ProjectTemplate" Path="Output\ProjectTemplates" />  
  </Assets>
```

These asset tags enable the .vsix to contain item and project templates.

During the build process TemplateBulider will write all of it's files under _obj\debug\ls-Templates_ or the more general _obj\<build-config>\ls-Templates_ path. As templates and snippets are processed the .zip files will be written into this folder as well. Those .zip files will be embedded in the generated .vsix in the following locations.

 - Output\ItemTemplates
 - Output\ProjectTemplates
 - Snippets

After the .targets file has been imported into the project there is no other special work needed to light up creating templates or snippets. You just have to create the files in the correct folder locations and naming conventions.

## How to build SideWaffle ##
Building SideWaffle is pretty simple, there are three options depending on your needs.

- Building SideWaffle in VS
- Building a Release version of SideWaffle from command line (_preparing for a release for example_)
- Building SideWaffle in "debug" mode

We will spell out each option below.

***Note: Currently there is a [known issue](https://github.com/ligershark/side-waffle/issues/38) in which you will receive a build failure on the first build (build before package restore). This is caused by the .targets file not being on disk before the build starts.***

### Building SideWaffle in VS ###

If you are working in VS, building SideWaffle is the same as building any other project. You can simply build the solution or project as you normally would. You can switch build configurations as you could any other project as well. If you build in Release mode the templates that start with "_Sample" will be excluded from the generated .vsix.


### Building a Release version of SideWaffle from command line ###

To build SideWaffle from the command line you can use the .cmd file at ```/build.cmd```




***TODO: WORK IN PROGRESS***







