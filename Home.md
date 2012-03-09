The **Metacello Scripting API** provides a clean and simple to use api for managing software projects based on Metacello. 

### Introduction
The API is project-oriented. Every command starts by specifying the project details like: *name*, *version*, and *repository url*. The  *repository url* specifies the location of the **Metacello configuration** to be used for the requested operation. Operations include the standard Metacello *load/fetch/record* commands as well as other commands that will be covered later.

#### Examples
The following command is used to load version **#stable** of the **Seaside30** project using the **ConfigurationOfSeaside30** found in the **http://www.squeaksource.com/Seaside30/** repository:

```Smalltalk
Metacello new
  project: 'Seaside30';
  version: #'stable';
  repository: 'http://www.squeaksource.com/MetacelloRepository/';
  load.
```

The **Metacello Scripting API** includes a built-in configuration search path ( http://www.squeaksource.com/MetacelloRepository/ by default) and default versions for loads, so that the above expression can be reduced to:

```Smalltalk
Metacello new
  project: 'Seaside30';
  load.
```

### Specification