SideWaffle is an open source project which is community driven.

## Goals

SideWaffle has two high level goals.

1. Create a Visual Studio Extension which contains a variety of high quality templates and snippets
1. Simplify the process of creating and maintaining templates and snippets for template developers

## Visual Studio Extension

The SideWaffle [Visual Studio extension](http://visualstudiogallery.msdn.microsoft.com/a16c2d07-b2e1-4a25-87d9-194f04e7a698) contains different item templates, project templates and snippets which apply to wide range of developers. Currently we are web heavy on content. The only reason for that is because the first people involved were web folks. We are working to expand the types of templates/snippets which are contained in SideWaffle. We are looking to recruit developers of different backgrounds to create templates. If you are interested please let us know and contribute!.

## Template and Snippet Framework

When we started building SideWaffle we knew that we wanted to create a VSIX where we can ship high quality templates. We also wanted to make sure that others could easily create their own "SideWaffles", or template packs. This would apply for community projects (i.e. [umbraco](https://github.com/warrenbuckley/Umbraco-VS-Project-Items), [F#](https://github.com/fsharp/FSharpCommunityTemplates),etc) as well as enterprise customers who want to have their own private template packs.

All of the template and snippet logic is contained in the [TemplateBuilder](https://github.com/ligershark/template-builder) NuGet package. It's really easy to create your own template pack. You don't even need for fork this repository. Take a look at [[How to create your-own template pack]] for more info.