TemplateBuilder doesn't support ASP.NET vNext yet, but that's ok because we can workaround it for now.

When creating your item or project template specify ```<ProjectType>ProjectK</ProjectType>```. For item templates you have to use one of the existing file names.

See the https://github.com/ligershark/side-waffle/commit/02797d51e7773b0dce55aa87c557c1aa8da17074 which shows this is use for item templates.