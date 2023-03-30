# Developer Mode - Parameters

Below provides an introduction to the use of parameters in the IDEA StatiCa Connection. Parameters can be used by [accessing the Developer Mode](https://github.com/idea-statica/ideastatica-public/wiki/Developer-Tools-in-IDEA-StatiCa-Connection).

## Table of Contents
1. [Introduction](#introduction)
    * [Parameters vs API](#parameters-vs-api) 
2. [Terminology](#terminology)
3. [Parameters](#parameters)
    * [Input](#input)
    * [Units](#units)
4. [Model Properties](model-properties)
    * [Model Property Validation](model-property-validation)
    * [Library Properties](#library-properties)
5. [Transferring Parameters Between Projects](#transferring-parameters-between-projects)

## 1. Introduction

IDEA StatiCa Connection v23 provides an improved experience for creating and setting parameters in an IDEA StatiCa Connection Project.

Parameters can be used to facilitate many functions including:
* Parametric templates.
* Connection sensitivity studies.
* Connection part optimisation.
* Machine learning algorithms and studies.

Parameters are specific to one item in a connection project. This allows parameters to be exported inside of connection templates which are saved from a connection project item. 

> It is recommended, although not required, that when using parameters, only one connection item is present in the connection project.

### Parameters vs API

Parameters can be seen as a middle ground between API functionally and the classic UI of the program. 

All functionality (input/outputs) of the program should ideally be available through the API, however, __Parameters__ allow for certain specific inputs to be linked within a connection project.

Enabling parameters allows easy access through a high-level call in the API, making it a lot easier for a user to programmatically update specifically targeted inputs without needing to understand the finer details of the API.  

Parameters also allow the passing of these high-level links across Connection projects, which is beneficial for designing similar connection types with different loading and geometry configurations.

### Accessing Parameters

Parameters can be accessed through the [Developer Tab](https://github.com/idea-statica/ideastatica-public/wiki/Developer-Tools-in-IDEA-StatiCa-Connection).

## 2. Terminology


