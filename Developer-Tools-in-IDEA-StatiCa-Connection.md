## How to Access Advanced User and Developer Tools

To access the additional advanced functionality and to define and modify parameters in the IDEA Connection project, you need to modify the `IdeaConnection.exe.config` file which is located in the installation directory (C:\Program Files\IDEA StatiCa\StatiCa [version]) - add (or modify) the section appSettings. You need to set the value UserMode = 16.

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <appSettings>
    <add key="UserMode" value="16" />
  </appSettings>
```

To access the Developer tab in Checkbot, locate the `IdeaCheckbot.exe.config` file in the same directory and modify it by adding the UserMode = 16.
```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <configSections>
    <sectionGroup name="userSettings" type="System.Configuration.UserSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089">
      <section name="IdeaStatiCa.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" allowExeDefinition="MachineToLocalUser" requirePermission="false" />
      <section name="IdeaCheckbot.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" allowExeDefinition="MachineToLocalUser" requirePermission="false" />
    </sectionGroup>
  </configSections>
  <appSettings>
    <add key="UserMode" value="16" />
  </appSettings>
  <startup>
```