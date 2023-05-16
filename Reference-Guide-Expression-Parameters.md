## Expression Parameter Reference

The below provides further information on using expressions in IDEA StatiCa Connection. 

## Table of contents
1. [Introduction](#introduction)
2. [Simple Functions](#simple-functions)
3. [Model Property Reference Functions](#model-reference-properties)
    * [Operation Reference Functions](#operation-reference-functions)
    * [Member Property Functions](#member-property-functions)

## Introduction

We use a third-party expression module called NCalc to enable the evaluation of expressions both in the Parameters functionality (developer tab) and special evaluation calls available in the Connection API. 

 > The below is an extension to the [ncalc documentation](https://github.com/ncalc/ncalc/wiki) where all standard math, logical operators and functions are explained.

On top of the out-of-the-box functions that are provided, several additional expressions functions are available within the Connection App to extend functionally specific to the IDEA StatiCa connection. These include providing functions that can reference existing geometric properties in a given connection, which can allow the driving of other specific connection detailing parameters.

## Simple Functions

The below table provides the basic expression functions typically required to enable the use of parameters: 

| **Expression** | **Description** | **Example Input** | **Example Ouput** |
| --- | -- | ---| --- |
| **ToString(..)** | Converts a number to a string |  ToString(2.1578) | `'2.1578'`
| **ToString(..)** | Concatenates multiple strings into one output |  ToString('M',20,' ','8.8') | `'M20 8.8'`
| **ToString(..)** | Each comma delineated input is also separately evaluated. `spacing` and `bolts` are previously defined parameters |  ToString([spacing],'*',[bolts]-1) | `'.075*3'`
| **RoundNumber(..)** | rounds a decimal number to an Integer |  Round(2.1578, 0) | `2` |
| **RoundNumber(..)** | rounds a decimal number to a precision three |  Round(2.1578, 3) | `2.158` |


## Model Property Reference Functions

Model property functions are an advanced feature, and should be limited where possible. Further enhancement of these will be made in the future.

### Operation Reference Functions

A list of functions that can retrieve model items and properties from Operations:

| **Expression** | **Description** | **Example Input** | **Example Ouput** |
| --- | -- | ---| --- |
| **BeamByOperationId(..)** | Gets the Member associate with the Operation of Id 1  |  BeamByOperationId(1) | `'C'`
| **GetBoltDiameter()** | returns the diameter of the bolt found in recent operations  |  GetBoltDiameter() | `20`

### Member Property Functions

The `GetValue()` Function can be used to extract model properties from the connection model. This enables the extraction of member information such as cross-section information, member geometry, etc. 

| **Expression** | **Description** | **Example Input** | **Example Ouput** |
| --- | -- | ---| --- |
| **GetValue(..)** | Gets a property associated with a member in the model, where C is the Member Name  |  GetValue('C', 'cssWidth') | `89`

#### Direct Access Member Properties
Item | Expression | Comment
---------|----------|---------
Cross Section Width | `GetValue('BeamByOperationId(1)','CssWidth')` | 
Cross Section Height | `GetValue('BeamByOperationId(1)','CssHeight')` | 
Flange Thickness | `GetValue('BeamByOperationId(1)','FlangeThickness')` | 
Web Thickness | `GetValue('BeamByOperationId(1)','WebThickness')` | 
InsertPointOnRefLine | `GetValue('BeamByOperationId(1)','InsertPointOnRefLine.X')` | 
DirVectX | `GetValue('BeamByOperationId(1)','DirVectX')` | 
DirVectY | `GetValue('BeamByOperationId(1)','DirVectY')` | 
DirVectZ | `GetValue('BeamByOperationId(1)','DirVectZ')` | 
Length | `GetValue('BeamByOperationId(1)','Length')` | 
Support Code | `GetValue('BeamByOperationId(1)','SupportCode')` | 
Material Name | `GetValue('BeamByOperationId(1)','MaterialName')` | 
Angle Alpha | `GetValue('BeamByOperationId(1)','AngleAlpha')` | 
Angel Beta | `GetValue('BeamByOperationId(1)','AngleBeta')` | 
Theoretical Length Y | `GetValue('BeamByOperationId(1)','TheoreticalLengthY')` | 
Theoretical Length Z | `GetValue('BeamByOperationId(1)','TheoreticalLengthZ')` | 


#### Further Member Properties 
Item | Expression | Comment
---------|----------|---------
Connection Point - X | `GetValue('BeamByOperationId(1)','ConnectionPoint.X')` | Gets the point of connection of this segment to the joint
Connection Point - Y | `GetValue('BeamByOperationId(1)','ConnectionPoint.Y')` | 
Connection Point - Z | `GetValue('BeamByOperationId(1)','ConnectionPoint.Z')` | 
Position On Ref Line | `GetValue('BeamByOperationId(1)','PositionOnRefLine')` | Gets the relative position of the ConnectionPoint on the ReferenceLine
Calculated Pin Position | `GetValue('BeamByOperationId(1)','CalculatedPinPosition')` | Gets the position of the calculated pinned connection. The position is measured on the local X-axis of the beam. The calculation is done according to the sizes and positions of bolts on this member
Is Bearing Member | `GetValue('BeamByOperationId(1)','IsBearingMember')` | Gets the flag of bearing member
Bounding Box in LCS - Height  | `GetValue('BeamByOperationId(1)','BoundingBoxInLcs.Height')` | Gets bounding box in the local coordinate system of the beam
Bounding Box in LCS - Width  | `GetValue('BeamByOperationId(1)','BoundingBoxInLcs.Width)` | 
Bounding Box in LCS - Length  | `GetValue('BeamByOperationId(1)','BoundingBoxInLcs.Length)` | 

### Member Cross Section Bounds

Item | Expression | Comment
---------|----------|---------
Height | `GetValue('BeamByOperationId(1)','CrossSection.Bounds.Height')` | 
Width | `GetValue('BeamByOperationId(1)','CrossSection.Bounds.Width')` | 
Bottom | `GetValue('BeamByOperationId(1)','CrossSection.Bounds.Bottom')` | 	 
Left | `GetValue('BeamByOperationId(1)','CrossSection.Bounds.Left')` | 	  		
Right | `GetValue('BeamByOperationId(1)','CrossSection.Bounds.Right')` | 	  		 		
Top | `GetValue('BeamByOperationId(1)','CrossSection.Bounds.Top')` |  		

### Member Relating Section Dimension Properties
Item | Expression | Comment
---------|----------|---------
Beam Plate Thk (Top Flange) | `GetBeamPlateThickness('BeamByOperationId(2)','TopFlange')` |
Beam Plate Thk (Bot Flange) | `GetBeamPlateThickness('BeamByOperationId(2)','BottomFlange')` |
Beam Plate Thk (Web) | `GetBeamPlateThickness('BeamByOperationId(2)','Web')` |

> If it does not find the given plate type, it returns the width of the 1st available plate.

### Beam Relating Section Properties

Item | Expression | Comment
---------|----------|---------
Area | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.A')` | Area of Cross Section
Av1 |  `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.Av1')` | Shear area Av1 (major principal axis)
Av2 | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.Av2')` | Shear area Av2 (minor principal axis)
Sx | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.Sx')` | The first moment of area related to the X axis
Sy | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.Sy')` | The first moment of area related to the Y axis
Ix | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.Ix')` | The second moment of area related to the X axis 		
Iy | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.Iy')` | The second moment of area related to the Y axis 		 		
I1 | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.I1')` | The principal second moment of area related to the first principal axis
I2 | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.I2')` | The principal second moment of area related to the second principal axis
Alpha | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.Alpha')` | Gets the angle, in radians, between system and principal axes		
It | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.It')` | Sant Vennant torsional constant   
Ixy | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.Ixy')` | The product moment of area
Cgx | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.Cgx')` | Gets the centre of gravity related to the X axis
Cgy | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.Cgy')` | Gets the centre of gravity related to the Y axis
Painting Surface | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.PaintingSurface')` | Painting surface as surface of 1m long part of beam with that cros section
Wpl1 | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.Wpl1')` | Plastic modulus related to major principal axis
Wpl2 | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.Wpl2')` | Plastic modulus related to minor principal axis
Wel1 | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.Wel1')` | Section modulus related to major principal axis
Wel2 | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.Wel2')` | Section modulus related to minor principal axis
Iw | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.Iw')` | Warping Constant
C | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.C')` | Torsion Constant
Rgx | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.Rgx')` | Gets the radius of gyration related to the X axis
Rgy | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.Rgy')` | Gets the radius of gyration related to the Y axis
Rg1 | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.Rg1')` | Gets the radius of gyration related to the first principal axis
Rg2 | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.Rg2')` | Gets the radius of gyration related to the second principal axis
x0 | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.x0')` | Shear centre distance from centroidal point in X direction
y0 | `GetValue('BeamByOperationId(1)','CrossSection.CssCharact.y0')` | Shear centre distance from centroidal point in Y direction

### Beam Relating Section Material

Item | Expression | Comment
---------|----------|---------
E | `GetValue('BeamByOperationId(1)','Material.E')` | Young's modulus
G | `GetValue('BeamByOperationId(1)','Material.G')` | Shear modulus
Poisson | `GetValue('BeamByOperationId(1)','Material.Poissons')` | Poisson's ratio
Unit Mass | `GetValue('BeamByOperationId(1)','Material.UnitMass')` | UnitMass
Specific Heat | `GetValue('BeamByOperationId(1)','Material.SpecificHeat')` | Specific heat capacity
Thermal Expansion | `GetValue('BeamByOperationId(1)','Material.ThermalExpansion')` | Thermal Expansion
Thermal Conductivity | `GetValue('BeamByOperationId(1)','Material.ThermalConductivity')` | Thermal Conductivity
Is Default Materail | `GetValue('BeamByOperationId(1)','Material.IsDefaultMaterial')` | True if material is default material from the code
