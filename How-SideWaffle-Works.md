SideWaffle consists of the following components.
 1. VSIX Project
 1. Template/Snippet content
 1. [TemplateBuilder](https://github.com/ligershark/template-builder) NuGet package

The [TemplateBuilder](https://github.com/ligershark/template-builder) NuGet package contains all of the logic, which is invoked during build, to populate the created .vsix file. Since that's the case this article is going to be more of a ***How does TemplateBuilder work***.

TemplateBuilder has a main MSBuild targets file,```ligershark.templates.targets``` ([source](https://github.com/ligershark/template-builder/blob/master/tools/ligershark.templates.targets)). When the TemplateBuilder NuGet package is installed into a project the build process for that project is extended. In SideWaffle the [TemplatePack](https://github.com/ligershark/side-waffle/tree/master/TemplatePack) project is a VSIX project that has this NuGet package installed. When this NuGet package is installed into a VSIX or VS Package project (_any project that outputs a .vsix file_) the following will build extensions will be executed.
 1. Convert contents under _ItemTemplates_ into item templates in the generated .vsix
 1. Convert contents under _ProjectTemplates_ into project templates in the generated .vsix
 1. Convert contents under _Snippets_ into snippets in the generated .vsix

***TODO: WORK IN PROGRESS***