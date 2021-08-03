There are different ideas about how to make the correct naming of pipes easier for users:

1. When connecting a pipe to a component in the GUI, the GUI knows how the component expects its inputs to be named and names the pipe accordingly, automatically (variant 1).
2. dck-files or ddck-files are generated automatically (either from a textual template or completely in Python like with the storage tank) for each TRNSYS unit based on the components and connections in the GUI JSON file. The pipe are specified by the user, saved in the JSON file and preserved when generating dck- or ddck-files.
3. Like 2. with the exception that the pipe name are not specified by the user but instead generated automatically based on the components and their connections in the GUI, e.g. `<input_component_name>-<output_component_name>`, roughly.
