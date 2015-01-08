
Skyport app definitions make it possible to invoke command line tools via function calls. This abstraction layer makes it easier to reuse tools and connect outputs and inputs of the tools to create scientific workflows with Skyport. 

App definitions are organized in packages, representing the set of all functions provided by one Linux container. Each app definition file represents one file. For example [Bowtie2.json](https://github.com/MG-RAST/Skyport/blob/master/app_definitions/Bowtie2.json) is a package that contains Bowtie2 functions to build a bowtie index and to do a bowtie search. Function names are composed of package name (defined by the file nam), tool name and tool mode specifier. In the example of Bowtie2 the function names would be Bowtie2.bowtie2-build.default and Bowtie2.bowtie2.default. The lowest level, the tool mode specifier makes it possible use different app definitions for the same command line tool, if the syntax of then different modes are considerably different. It also could be used to implement app definitions for the same tool with different default parameter settings.

An app definition package specifies the docker image ("dockerimage") and the functions ("commands") that are defined: 
```text
{
    "dockerimage" : "skyport/bowtie2:2.1.0",
    "commands"  : {
        ...
    }
}
```

The dockerimage field identifies a docker image stored in the Shock server. Please see ... for documentation on how to store docker images in Shock. This identifier is used by the AWE workers to download docker images from Shock. The dockerimage field has to have the format REPO/NAME:VERSIONTAG. VERSIONTAG can either be a specific version or the keyword "latest", for example, "skyport/bowtie2:latest". In that case the AWE worker will try to find 





Supported version string formats (TODO)
Examples:
2.0.0 > 1.0.0
1.0.1 > 1.0.0
1.0.1 > 1.0.1b
20140203 > 20140202



