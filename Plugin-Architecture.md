# Plugin Architecture

On a high level, plugins are provided as classes by separate assemblies (with one or more plugin in each assembly) and consumed by the main program to perform tasks such as loading files, filtering image stacks or segmentation.
Plugins are accessed via a set of standardized interfaces that are defined in a separate assembly.

Plugins should be identifiable within the application and provide both adequate information to the main program to embed them in the menu structure as well as functions that accomplish the purpose of the plugin itself. Since the functional interfaces required by different types of plugins (file-loading versus filtering for example) are likely different, the idea would be for each plugin class to implement two separate interfaces. One interface that every plugin class implements regardless of type and one that is type-specific.

To allow passing of image data between the plugins and the application the plugin API will also contain the definition of an ImageStack class which will be used to represent the 4D stacks throughout the program.

## Plugin interfaces
TODO

## ImageStack class

Class to represent time-series of 3D stacks. Should have flexibility to accommodate both xyz-t as well as xyt-z ordered data.
