This doc covers the latest method to create a project template. The experience to create a project template has significantly changed in December 2013, this doc covers the new method.

Steps to add a new project template to SideWaffle
 1. Fork [SideWaffle](https://github.com/ligershark/side-waffle) if you haven't already and open ```SideWaffle.sln```
 1. Copy the project that you want to use as a template under the side-waffle folder
 1. Add the project to the solution
 1. In the TemplatePack project add a reference the project you just added
 1. Add the following files to the target project to turn it into a template
   1. ```_preprocess.xml``` (_Must be in the root folder, and must define the ```Path``` attribute on ```TemplateInfo```
   1. ```_Definitions\_project.vstemplate.xml```

For the steps where you add the ```_preprocess.xml``` and ```_Definitions\_project.vstemplate.xml``` files you can use ...