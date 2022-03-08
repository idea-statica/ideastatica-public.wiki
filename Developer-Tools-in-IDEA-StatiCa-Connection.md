## How to Access Advanced User and Developer Tools

To be able to get access to additional advanced buttons and to define and modify parameters in the idea connection project you need to modify the `IdeaConnection.exe.config` file which is located in the installation directory (C:\Program Files\IDEA StatiCa\StatiCa [version]) - add (or modify) the section appSettings. There should be value UserMode = 16

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
	<appSettings>
		<add key="UserMode" value="16" />
	</appSettings>
```