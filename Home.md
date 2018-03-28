Welcome to the OpenModelVisualization wiki!

The project is a proof of concept and you have to deal with the following restrictions:
 - you have to build FMILibrary and FMUSimulator for your target platform and add them as dlls to your unity root dir
 - you have to generate the FMU and the visual.XML file for your model with OpenModelica
 - currently, only CAD-file visualization is supported, but you have to convert the stl/dxf files to a dae file using blender or another apppropriate software, please change the fiel paths in the visual xml file accordingly
