##<a name="aproject"></a>A Project
**A Project** is a collection of [Monticello packages](Monticellopackage) and [required projects](#requiredprojects). **A Project** has a name and is managed with a [Metacello configuration](#configuration).

##<a name="configuration"></a>Metacello Configuration
A **Metacello Configuration** is a [Monticello package](Monticellopackage) whose name follows the convention of prefixing the project name with 'ConfigurationOf'. The **ConfigurationOf** package contains a single class of the same name.

The methods in the **ConfigurationOf** class define a collection of [Metacello versions](#metacelloversion). When executed the methods produce an instance of the class [MetacelloProject](#metacelloproject).

##<a name="metacelloproject"></a>Metacello Project
A **Metacello Project** is produced by sending the **#project** message to a [configuration class](#configuration), as follows:
```
ConfigurationOfSample project.
```
##<a name="metacelloversion"></a>Metacello Version
A [**Metacello Version**](#metacelloversion) is produced by sending the **version:** message to a [Metacello Project](#metacelloproject) as follows:
```
ConfigurationOfSample project version: '1.0'.
```
A **Metacello Version** is a declaration of the [Monticello package](Monticellopackage) versions and [required project](#requiredprojects) versions that comprise the **Metacello Version**.

A **Metacello Version** is made up of two components: a [baseline version](#baselineversion) and a [literal version](#literalversion).

##<a name="baselineversion"></a>Baseline Version
A **Baseline Version** defines project structure:

 * [project repository](#projectrepository)
 * package and [required project](#requiredprojects) dependencies
 * [package groups](packagegroups)

Here is a sample specification for a **Baseline Version**:
```
<version: '1.0-baseline'>
spec
      for: #'common'
      do: [ 
          spec blessing: #baseline.
          spec
              project: 'External'
              with: [ 
                  spec 
                      version: '1.0-baseline';
                      repository: 'http://example.com/external' ].
          spec
              package: 'Sample-Core' with: [ spec requires: 'External']; 
              package: 'Sample-Tests' with: [ spec requires: 'Sample-Core' ].
          spec
              group: 'default' with: #('Sample-Core') ].
```
##<a name="literalversion"></a>Literal Version
A **Literal Version** defines the explicit version for each [Monticello package](Monticellopackage) and [required project](#requiredprojects).

Here is a sample specification for a **Literal Version**:
```
<version: '1.0' imports: #('1.0-baseline')>
spec
      for: #'common'
      do: [ 
          spec blessing: #release.
          spec project: 'External' with: '1.0'.
          spec
              package: 'Sample-Core' with: 'Sample-Core-dkh.398'; 
              package: 'Sample-Tests' with: 'Sample-Tests-dkh.15' ].

```

##<a name="yourproject"></a>Your Project
**Your Project** is the project that you are working on. You are intimate with the details of the project and you use the [project configuration](Configuration) to record your knowledge of the relationships between the  [Monticello packages](Monticellopackage) and [required projects](#requiredprojects) that make up **Your Project**, so that others may load and use your project effectively.

##<a name="loadedprojects"></a>Loaded Projects
**Loaded Projects** is the list of [projects](#aproject) that are currently loaded in your image. The list may or may not be directly related to what you are doing. Some projects provide development environment features, some projects are there for fun, some projects are there to support [**Your Project**](#yourproject). 

##<a name="requiredprojects"></a>Required Projects

##<a name="projectrepository"></a>Project Repository

##<a name="packagegroups"></a>Package Groups

##<a name="projectversion"></a>Project Version

