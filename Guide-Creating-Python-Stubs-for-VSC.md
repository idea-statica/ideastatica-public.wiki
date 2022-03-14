The following explains how to enable auto-completion of code in Visual Studio Code (VSC). 

### Software Requirements:
* Visual Studio
* GitHub Desktop (Optional)

# Create Stubs Files

In order to get auto-completion working for imported IDEA Modules in Visual Studio Code when using Python, you need to create a Python 'stubs' folder for IDEA StatiCa modules. Stubs folders contain the skeleton information of a module that can be read by VSC to provide auto-completion. 

There are a number of tools that can create stub files for a .Net assembly: A good opensource tool we have found is developed by McNeel called PyStubler. This is used by McNeel to generate the stubs for their own .Net assemblies. We will use it here, to generate stubs for `IdeaStatiCa.Plugin` and `IdeaRS.OpenModel`.

1. Clone the repository of [pythonstubs](https://github.com/mcneel/pythonstubs) to your computer. If you are a Github beginner, we recommend downloading Github desktop.
2. Open the pythonstubs Repository folder and open the **PyStubler** solution which is located in the 'builder' folder.   



