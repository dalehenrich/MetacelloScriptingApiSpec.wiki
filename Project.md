The Metacello Scripting API is all about manipulating projects. The project in the Metacello Scripting API is very similar to the project spec that you use when defining external references in a baseline version:
```
    spec
        project: 'Gofer'
        with: [ 
            spec
                className: 'ConfigurationOfGofer';
                versionString: '1.0';
                loads: #('Core');
                repository: 'http://seaside.gemstone.com/ss/metacello' ]
```
with minor differences:
```
    Metacello new
        project: 'Gofer';
        version: '1.0';
        repository: 'http://seaside.gemstone.com/ss/metacello';
        load: #('Core').
```
The Metacello Scripting API constructs the name of the configuration class by tacking a 'ConfigurationOf' on the front of the **projectName**.

##Tracking Loaded Projects
The Metacello Scripting API keeps track of the projects that are loaded into your image. The map is keyed by **project name** and the value is an instance of MetacelloProject using the **name**, **version**, and **repository** fields.

##Registered Projects
One may **register** a project with the Metacello Scripting API, specifying a **name**, **version**, and **repository**.

##Pinning Projects
The Metacello Scripting API has an *affinity* for project versions that are **tracked or registered**. 

When a **load** is initiated through the Metacello Scripting API, Metacello will use the **version** and **repository** for the **tracked or registered** projects rather than the ones specified by the configurations.
 


