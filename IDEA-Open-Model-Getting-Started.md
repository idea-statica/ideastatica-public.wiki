# Getting Started with IDEA Open Model

## What is OpenModel




## OpenElementId

Each class that is placed into a Type list contained in the OpenModel object inherits from the OpenModel base class object, OpenElementId.

The OpenElementId has one property 'Id' which all concrete classes inherit. This Id is an Integer and must be greater than 0 when added to the appropriate list in the OpenModel.



## Adding Elements to Open Model

If you do not care about the Id which is assigned to the OpenElementId object when applied to a list you can automate the Id selection by using the `AddObject()` method on the OpenModel object.

```csharp
int assignedId = openModel.AddObject(myIOMObject)
```
You can also get the next available Id in a particular list by using the '




