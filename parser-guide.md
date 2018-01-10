Parsers are used to process and extract data from log files. The goal of this guide is to implemtent a custom logfile parser that can provide data to the plotting and analysis components. 

## Create a new project
Open visual studio 2015 or newer and create a new C# library project

## Add references
Add the following references PluginFramework.dll

## Implement the IParserFactory and IParser interfaces
Create one new class that implement IParserFactory and uses the PluginAttribute
Create one new class that implement IParser interface. 
