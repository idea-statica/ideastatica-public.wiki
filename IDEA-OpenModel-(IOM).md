The IDEA Open Model (IOM) provides a C# framework to create/describe any FEA or BIM model. 

The source code is located here. [IdeaRS.OpenModel](https://github.com/idea-statica/ideastatica-public/blob/main/src/IdeaRS.OpenModel)

The primary classes of the IOM are:
* [`OpenModel`](https://github.com/idea-statica/ideastatica-public/blob/main/src/IdeaRS.OpenModel/OpenModel.cs)- Provides geometrical representation and structural information about geometry, materials, and loading of a structure and is used for exchanging data with IDEA StatiCa and any other FEA or CAD application. 
* [`OpenModelResult`](https://github.com/idea-statica/ideastatica-public/blob/main/src/IdeaRS.OpenModel/OpenModelResult.cs) - Provides a store of member force results from an FEA analysis. References Elements, Members, Load Cases from the OpenModel. 

IDEA Open Model is available as NuGet package: <https://www.nuget.org/packages/IdeaStatiCa.OpenModel/>

## Examples

These examples show how to create an Idea Open Model for various types of structures.

### Steel Structures

* [Steel Frame Example](https://github.com/idea-statica/ideastatica-public/tree/main/src/Examples/IOM) - Step by Step on generating the IOM Model of a Steel Frame, including the definition of one connection point. 

### Concrete Structures

* [Concrete Column](https://github.com/idea-statica/ideastatica-public/blob/main/docs/rcs/rcs-column.md)
* [Reinforced Beam](https://github.com/idea-statica/ideastatica-public/blob/main/docs/rcs/rcs-reinforced-beam.md)
* [Prestressed Beam](https://github.com/idea-statica/ideastatica-public/blob/main/docs/rcs/rcs-prestressed-beam.md)


## Documentation 
* [Units](https://github.com/idea-statica/ideastatica-public/wiki/IOM-Model-Basics) - IOM Unit System Reference
* [Co-ordinate Systems](https://github.com/idea-statica/ideastatica-public/wiki/IOM-Coordinate-Systems) - IOM Co-ordinate System Reference
* [Model Settings](https://github.com/idea-statica/ideastatica-public/wiki/IOM-Model-Basics) - Units and Model Settings
* [Materials](https://github.com/idea-statica/ideastatica-public/wiki/IOM-Materials) - Definition or Primary Materials
* [Connection Materials and Products](https://github.com/idea-statica/ideastatica-public/wiki/IOM-Connection-Materials-and-Products) - Bolt/Weld Grades and Bolt Assemblies 
* [Cross-Section Properties](https://github.com/idea-statica/ideastatica-public/wiki/IOM-Cross-Section-Properties) - Documentation on creating IdeaSatiCa Cross-Sections using IOM.
* [Geometry](https://github.com/idea-statica/ideastatica-public/wiki/IOM-Geometry) - Elements/Members/Points/Nodes
* [Connection Data](https://github.com/idea-statica/ideastatica-public/wiki/IOM-Connection-Data) - Generating Connection Elements
* [Load Case and Combinations](https://github.com/idea-statica/ideastatica-public/wiki/IOM-Load-Groups,-Cases-and-Combinations) - Load Case and Combination Extraction
* [Member Force Results](https://github.com/idea-statica/ideastatica-public/wiki/IOM-Member-Force-Result-Data) - Member Result Force  Extraction
* [IOM Serialization](https://github.com/idea-statica/ideastatica-public/wiki/IOM-Serialization) - Reading and Writing the OpenModel, OpenModelResult and OpenModel Container

Further specific package documentation can be found [here](https://idea-statica.github.io/ideastatica-public/docs/latest/api-iom/index.html)

## Further Information

