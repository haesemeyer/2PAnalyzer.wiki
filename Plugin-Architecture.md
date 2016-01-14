## Plugin Architecture

On a high level plugins are provided by separate assemblies (with one or more plugin in each assembly) and consumed by the main program to perform tasks such as loading files, filtering image stacks or segmentation.
Plugins are accessed via a set of standardized interfaces that are defined in a separate assembly.