The **Metacello Scripting API** provides a clean and simple to use api for managing software projects based on Metacello. 

### Introduction
The API is project-oriented. Every command starts by specifying the project details like: *name*, *version*, and *repository url*. The  *repository url* specifies the location of the **Metacello configuration**.

The following command is used to load version **3.0.6.3** of the **Seaside30** project using the **ConfigurationOfSeaside30** found in the **http://www.squeaksource.com/Seaside30/** repository:

```Smalltalk
Metacello new
  project: 'Seaside30';
  version: '3.0.6.3';
  repository: 'http://www.squeaksource.com/Seaside30/';
  load.
```

### Specification